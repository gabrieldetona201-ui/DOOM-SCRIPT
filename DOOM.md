--[[
	DOOM Hub | Ninja Civilization | dev v0.1.0 | alvo: Delta (Luau, lado do cliente)
	Dados do jogo (remotes, caminhos de valores, pasta de bases, nomes de recursos) NAO estao
	embutidos: sao descobertos/configurados pela aba Dev e ficam salvos em DOOM_NinjaCivilization.json.
]]

local genv = (getgenv and getgenv()) or _G
if genv.DOOM_HUB and genv.DOOM_HUB.Unload then pcall(genv.DOOM_HUB.Unload) end

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UIS = game:GetService("UserInputService")
local HttpService = game:GetService("HttpService")
local Stats = game:GetService("Stats")
local TeleportService = game:GetService("TeleportService")
local VirtualUser = game:GetService("VirtualUser")
local LocalPlayer = Players.LocalPlayer

local VERSION = "dev v0.1.0"
local CONFIG_FILE = "DOOM_NinjaCivilization.json"
local Alive = true

-------------------------------------------------------------------------------
-- Base: maid, log, safe
-------------------------------------------------------------------------------
local Maid = { items = {} }
function Maid.add(x)
	Maid.items[#Maid.items + 1] = x
	return x
end
function Maid.clean()
	for i = #Maid.items, 1, -1 do
		local x = Maid.items[i]
		local t = typeof(x)
		if t == "RBXScriptConnection" then
			x:Disconnect()
		elseif t == "Instance" then
			x:Destroy()
		elseif t == "function" then
			pcall(x)
		end
	end
	Maid.items = {}
end

local Log = { lines = {}, onChange = nil }
function Log.add(level, msg)
	Log.lines[#Log.lines + 1] = string.format("[%s] %s %s", os.date("%H:%M:%S"), level, tostring(msg))
	if #Log.lines > 60 then table.remove(Log.lines, 1) end
	if Log.onChange then pcall(Log.onChange) end
end

local function safe(tag, fn, ...)
	local ok, err = pcall(fn, ...)
	if not ok then Log.add("ERRO", tag .. ": " .. tostring(err)) end
	return ok
end

local function clamp(x, a, b) return math.max(a, math.min(b, x)) end

-------------------------------------------------------------------------------
-- Config (persistencia)
-------------------------------------------------------------------------------
local Config = {
	flags = {},        -- valores de controles (sliders, inputs, toggles persistentes)
	fieldPaths = {},   -- override manual dos campos de perfil
	bindings = {},     -- remotes capturados: nome -> {path, class, n, args}
	keywords = {},     -- palavras-chave de recursos do Farm
	basesPath = "",    -- caminho da pasta de bases
	menuKey = "RightShift",
}

local function hasFS()
	return type(isfile) == "function" and type(readfile) == "function" and type(writefile) == "function"
end

local function isPrim(args, n)
	for i = 1, n do
		local t = type(args[i])
		if not (t == "string" or t == "number" or t == "boolean") then return false end
	end
	return true
end

local function saveConfig()
	if not hasFS() then return false end
	local copy = {
		flags = Config.flags, fieldPaths = Config.fieldPaths, keywords = Config.keywords,
		basesPath = Config.basesPath, menuKey = Config.menuKey, bindings = {},
	}
	for name, b in pairs(Config.bindings) do
		if isPrim(b.args, b.n) then
			copy.bindings[name] = { path = b.path, class = b.class, n = b.n, args = b.args }
		end
	end
	local ok, enc = pcall(function() return HttpService:JSONEncode(copy) end)
	if not ok then Log.add("ERRO", "salvar (encode): " .. tostring(enc)) return false end
	local ok2, err = pcall(writefile, CONFIG_FILE, enc)
	if not ok2 then Log.add("ERRO", "salvar (arquivo): " .. tostring(err)) return false end
	return true
end

local function loadConfig()
	if not (hasFS() and type(isfile) == "function" and isfile(CONFIG_FILE)) then return end
	local ok, data = pcall(function() return HttpService:JSONDecode(readfile(CONFIG_FILE)) end)
	if not ok or type(data) ~= "table" then Log.add("ERRO", "config invalida, usando padrao") return end
	for k, v in pairs(data) do
		if Config[k] ~= nil and type(v) == type(Config[k]) then Config[k] = v end
	end
	for _, b in pairs(Config.bindings) do b.args = b.args or {} end
end
loadConfig()

-------------------------------------------------------------------------------
-- Helpers
-------------------------------------------------------------------------------
local function new(class, props, parent)
	local o = Instance.new(class)
	for k, v in pairs(props) do o[k] = v end
	if parent then o.Parent = parent end
	return o
end

local function guiParent()
	if type(gethui) == "function" then
		local ok, h = pcall(gethui)
		if ok and h then return h end
	end
	local ok, cg = pcall(function() return game:GetService("CoreGui") end)
	if ok and cg then return cg end
	return LocalPlayer:WaitForChild("PlayerGui")
end

local function resolveFromGame(path)
	if type(path) ~= "string" or path == "" then return nil end
	local cur = game
	for raw in string.gmatch(path, "[^%.]+") do
		local seg = raw
		if not (seg == "game" and cur == game) then
			if string.lower(seg) == "workspace" and cur == game then seg = "Workspace" end
			cur = cur and cur:FindFirstChild(seg)
		end
	end
	if cur == game then return nil end
	return cur
end

local function localRoot()
	local c = LocalPlayer.Character
	return c and c:FindFirstChild("HumanoidRootPart")
end
local function localHumanoid()
	local c = LocalPlayer.Character
	return c and c:FindFirstChildOfClass("Humanoid")
end

local function fmt(v)
	if v == nil then return "N/A" end
	if type(v) == "number" then return tostring(math.floor(v * 100 + 0.5) / 100) end
	return tostring(v)
end

-- UI / controles (preenchidos mais abaixo, usados pelos modulos em tempo de execucao)
local UI = { tabs = {}, order = {}, panels = {}, active = nil }
local Flags = {}
local function V(key, default)
	local c = Flags[key]
	if c then return c.Get() end
	return default
end

-------------------------------------------------------------------------------
-- Dados do jogador (campos de perfil: override manual > heuristica por nome)
-------------------------------------------------------------------------------
local HINTS = {
	Clan = { "clan" }, Village = { "village", "vila" }, Rank = { "rank", "position", "cargo" },
	Kage = { "kage" }, Age = { "age", "idade" }, XP = { "xp", "exp" }, Spins = { "spin" },
	Eyes = { "eye", "olho" }, Base = { "base" },
}
local Data = { cache = setmetatable({}, { __mode = "k" }) }
local MAX_SCAN = 600

local function scalar(v)
	local t = type(v)
	return t == "string" or t == "number" or t == "boolean"
end

function Data.reset() Data.cache = setmetatable({}, { __mode = "k" }) end

function Data.parse(spec)
	if string.sub(spec, 1, 5) == "attr:" then return { kind = "pattr", name = string.sub(spec, 6), src = spec } end
	if string.sub(spec, 1, 5) == "char:" then return { kind = "cattr", name = string.sub(spec, 6), src = spec } end
	return { kind = "path", path = spec, src = spec }
end

function Data.read(plr, e)
	if e.kind == "pattr" then return plr:GetAttribute(e.name) end
	if e.kind == "cattr" then
		local c = plr.Character
		return c and c:GetAttribute(e.name)
	end
	if e.kind == "inst" then
		if e.inst and e.inst.Parent then return e.inst.Value end
		return nil
	end
	if e.kind == "path" then
		local cur = plr
		for seg in string.gmatch(e.path, "[^%.]+") do cur = cur and cur:FindFirstChild(seg) end
		if cur and cur:IsA("ValueBase") then return cur.Value end
	end
	return nil
end

function Data.find(plr, hints)
	if not hints then return nil end
	local function match(name)
		local l = string.lower(name)
		for _, h in ipairs(hints) do
			if string.find(l, h, 1, true) then return true end
		end
		return false
	end
	for k, v in pairs(plr:GetAttributes()) do
		if scalar(v) and match(k) then return { kind = "pattr", name = k, src = "attr:" .. k } end
	end
	local n = 0
	for _, d in ipairs(plr:GetDescendants()) do
		n = n + 1
		if n > MAX_SCAN then break end
		if d:IsA("ValueBase") and match(d.Name) then
			local ok, v = pcall(function() return d.Value end)
			if ok and scalar(v) then
				local full = d:GetFullName()
				local base = plr:GetFullName() .. "."
				local rel = (string.sub(full, 1, #base) == base) and string.sub(full, #base + 1) or full
				return { kind = "inst", inst = d, src = rel }
			end
		end
	end
	local c = plr.Character
	if c then
		for k, v in pairs(c:GetAttributes()) do
			if scalar(v) and match(k) then return { kind = "cattr", name = k, src = "char:" .. k } end
		end
	end
	return nil
end

function Data.get(plr, field)
	local c = Data.cache[plr]
	if not c then c = {} Data.cache[plr] = c end
	local e = c[field]
	local now = os.clock()
	if (not e) or (e.miss and now > e.retry) or (e.kind == "inst" and not (e.inst and e.inst:IsDescendantOf(plr))) then
		local override = Config.fieldPaths[field]
		if override and override ~= "" then e = Data.parse(override) else e = Data.find(plr, HINTS[field]) end
		if not e then e = { miss = true, retry = now + 5 } end
		c[field] = e
	end
	if e.miss then return nil end
	local ok, v = pcall(Data.read, plr, e)
	if ok then return v end
	return nil
end

function Data.source(plr, field)
	local c = Data.cache[plr]
	local e = c and c[field]
	if e and not e.miss then return e.src end
	return "nao encontrado"
end

-------------------------------------------------------------------------------
-- Bindings (remotes capturados) + Remote Logger
-------------------------------------------------------------------------------
local Bindings = {}
local BindInst = {}

function Bindings.get(name) return Config.bindings[name] end

function Bindings.fire(name)
	local b = Config.bindings[name or ""]
	if not b then return false, "sem bind '" .. tostring(name) .. "' (capture em Dev)" end
	local r = BindInst[name]
	if not (r and r.Parent) then
		r = resolveFromGame(b.path)
		BindInst[name] = r
	end
	if not r then return false, "remote nao encontrado: " .. b.path end
	local n = b.n or #b.args
	if r:IsA("RemoteEvent") then
		r:FireServer(table.unpack(b.args, 1, n))
		return true
	elseif r:IsA("RemoteFunction") then
		task.spawn(function() pcall(r.InvokeServer, r, table.unpack(b.args, 1, n)) end)
		return true
	end
	return false, "classe inesperada: " .. r.ClassName
end

local Logger = { on = false, hooked = false, seen = {}, order = {}, selected = nil }

function Logger.record(self_, method, packed)
	if not Logger.on then return end
	local ok, path = pcall(function() return self_:GetFullName() end)
	if not ok then return end
	local cls = self_.ClassName
	if cls ~= "RemoteEvent" and cls ~= "RemoteFunction" then return end
	local e = Logger.seen[path]
	if not e then
		if #Logger.order >= 150 then return end
		e = { path = path, class = cls, count = 0 }
		Logger.seen[path] = e
		Logger.order[#Logger.order + 1] = path
	end
	e.count = e.count + 1
	e.last = packed
end

function Logger.hook()
	if Logger.hooked then return true end
	if type(hookmetamethod) ~= "function" or type(getnamecallmethod) ~= "function" then return false end
	local old
	local wrap = (type(newcclosure) == "function") and newcclosure or function(f) return f end
	local ok, err = pcall(function()
		old = hookmetamethod(game, "__namecall", wrap(function(self_, ...)
			local m = getnamecallmethod()
			if Logger.on and (m == "FireServer" or m == "InvokeServer") and typeof(self_) == "Instance" then
				local skip = type(checkcaller) == "function" and checkcaller()
				if not skip then task.defer(Logger.record, self_, m, table.pack(...)) end
			end
			return old(self_, ...)
		end))
	end)
	if not ok then Log.add("ERRO", "hook namecall: " .. tostring(err)) return false end
	Logger.hooked = true
	return true
end

local function preview(p)
	if not p then return "(sem chamadas)" end
	local out = {}
	for i = 1, math.min(p.n, 6) do
		local v = p[i]
		local s = (typeof(v) == "Instance") and ("<" .. v.ClassName .. ":" .. v.Name .. ">") or tostring(v)
		if #s > 40 then s = string.sub(s, 1, 40) .. "..." end
		out[#out + 1] = s
	end
	return "args(" .. p.n .. "): " .. table.concat(out, ", ")
end

-------------------------------------------------------------------------------
-- ESP (Players e Bases) com BillboardGui
-------------------------------------------------------------------------------
local ESP = { players = {}, bases = {}, token = nil, holder = nil }

local function ensureHolder()
	if ESP.holder and ESP.holder.Parent then return ESP.holder end
	ESP.holder = new("Folder", { Name = "DOOM_ESP" }, guiParent())
	Maid.add(ESP.holder)
	return ESP.holder
end

local function makeBillboard(height)
	local bb = new("BillboardGui", {
		Name = "e", AlwaysOnTop = true, Size = UDim2.fromOffset(240, height),
		StudsOffset = Vector3.new(0, 3, 0), ResetOnSpawn = false, Enabled = false,
	}, ensureHolder())
	local txt = new("TextLabel", {
		BackgroundTransparency = 1, Size = UDim2.new(1, 0, 1, -8), Font = Enum.Font.GothamBold,
		TextSize = 12, TextColor3 = Color3.fromRGB(235, 245, 238), TextStrokeTransparency = 0.4,
		TextYAlignment = Enum.TextYAlignment.Bottom, TextWrapped = true, Text = "",
	}, bb)
	local barBg = new("Frame", {
		AnchorPoint = Vector2.new(0.5, 1), Position = UDim2.new(0.5, 0, 1, 0), Size = UDim2.fromOffset(110, 5),
		BackgroundColor3 = Color3.fromRGB(20, 20, 20), BorderSizePixel = 0,
	}, bb)
	local fill = new("Frame", { Size = UDim2.new(1, 0, 1, 0), BackgroundColor3 = Color3.fromRGB(46, 204, 113), BorderSizePixel = 0 }, barBg)
	return { bb = bb, txt = txt, bar = barBg, fill = fill, last = "" }
end

local function joinParts(parts) return table.concat(parts, "  |  ") end

local function playerText(plr, hum, root, dist)
	local lines = {}
	local l1 = {}
	if V("esp.name", true) then l1[#l1 + 1] = plr.Name end
	if V("esp.clan", true) then l1[#l1 + 1] = "[" .. fmt(Data.get(plr, "Clan")) .. "]" end
	if #l1 > 0 then lines[#lines + 1] = table.concat(l1, " ") end
	local l2 = {}
	if V("esp.eyes", true) then l2[#l2 + 1] = "Olho: " .. fmt(Data.get(plr, "Eyes")) end
	if V("esp.village", true) then l2[#l2 + 1] = "Vila: " .. fmt(Data.get(plr, "Village")) end
	if #l2 > 0 then lines[#lines + 1] = joinParts(l2) end
	local l3 = {}
	if V("esp.base", false) then l3[#l3 + 1] = "Base: " .. fmt(Data.get(plr, "Base")) end
	if V("esp.age", true) then l3[#l3 + 1] = "Idade: " .. fmt(Data.get(plr, "Age")) end
	if #l3 > 0 then lines[#lines + 1] = joinParts(l3) end
	local l4 = {}
	if V("esp.hp", true) then l4[#l4 + 1] = string.format("HP %d/%d", math.floor(hum.Health), math.floor(hum.MaxHealth)) end
	if V("esp.dist", true) and dist then l4[#l4 + 1] = string.format("%dm", math.floor(dist)) end
	if V("esp.pos", false) then
		local p = root.Position
		l4[#l4 + 1] = string.format("(%d, %d, %d)", math.floor(p.X), math.floor(p.Y), math.floor(p.Z))
	end
	if #l4 > 0 then lines[#lines + 1] = joinParts(l4) end
	return table.concat(lines, "\n")
end

function ESP.updatePlayer(plr, e, lroot)
	local c = plr.Character
	local hum = c and c:FindFirstChildOfClass("Humanoid")
	local root = c and c:FindFirstChild("HumanoidRootPart")
	local head = c and c:FindFirstChild("Head")
	if not (hum and root and head) then e.bb.Enabled = false return end
	local dist = lroot and (root.Position - lroot.Position).Magnitude or nil
	if dist and dist > V("esp.maxdist", 1500) then e.bb.Enabled = false return end
	if e.bb.Adornee ~= head then e.bb.Adornee = head end
	local s = playerText(plr, hum, root, dist)
	if s ~= e.last then e.txt.Text = s e.last = s end
	local showBar = V("esp.hp", true)
	e.bar.Visible = showBar
	if showBar then
		local f = (hum.MaxHealth > 0) and clamp(hum.Health / hum.MaxHealth, 0, 1) or 0
		e.fill.Size = UDim2.new(f, 0, 1, 0)
		e.fill.BackgroundColor3 = Color3.fromRGB(220, 60, 60):Lerp(Color3.fromRGB(46, 204, 113), f)
	end
	e.bb.Enabled = true
end

local function partOf(inst)
	if not inst then return nil end
	if inst:IsA("BasePart") then return inst end
	if inst:IsA("Attachment") then return inst.Parent end
	if inst:IsA("Model") then return inst.PrimaryPart or inst:FindFirstChildWhichIsA("BasePart", true) end
	return inst:FindFirstChildWhichIsA("BasePart", true)
end

local function ownerOf(inst)
	for k, v in pairs(inst:GetAttributes()) do
		if string.find(string.lower(k), "owner", 1, true) and (type(v) == "string" or type(v) == "number") then
			return tostring(v)
		end
	end
	local n = 0
	for _, d in ipairs(inst:GetDescendants()) do
		n = n + 1
		if n > 200 then break end
		if d:IsA("ValueBase") and string.find(string.lower(d.Name), "owner", 1, true) then
			local v = d.Value
			if typeof(v) == "Instance" then return v.Name end
			if v ~= nil then return tostring(v) end
		end
	end
	return nil
end

local function playerFromOwner(s)
	if not s then return nil end
	local p = Players:FindFirstChild(s)
	if p and p:IsA("Player") then return p end
	local id = tonumber(s)
	if id then return Players:GetPlayerByUserId(id) end
	return nil
end

function ESP.baseList()
	local out = {}
	local folder = resolveFromGame(Config.basesPath)
	if not folder then return out, false end
	for _, child in ipairs(folder:GetChildren()) do
		local part = partOf(child)
		if part then out[#out + 1] = { inst = child, part = part, name = child.Name } end
	end
	return out, true
end

function ESP.stepBases(lroot)
	local list, ok = ESP.baseList()
	if not ok then return end
	local seen = {}
	for _, b in ipairs(list) do
		seen[b.inst] = true
		local e = ESP.bases[b.inst]
		if not e then
			e = makeBillboard(70)
			e.bar.Visible = false
			e.ownerAt = -1e9
			ESP.bases[b.inst] = e
		end
		if os.clock() - e.ownerAt > 5 then
			e.owner = ownerOf(b.inst)
			e.ownerAt = os.clock()
		end
		local dist = lroot and (b.part.Position - lroot.Position).Magnitude or nil
		if dist and dist > V("esp.basemax", 3000) then
			e.bb.Enabled = false
		else
			if e.bb.Adornee ~= b.part then e.bb.Adornee = b.part end
			local lines = { "Base: " .. b.name }
			local l2 = {}
			if V("esp.baseowner", true) then l2[#l2 + 1] = "Dono: " .. fmt(e.owner) end
			if V("esp.baseclan", true) then
				local op = playerFromOwner(e.owner)
				l2[#l2 + 1] = "Cla: " .. fmt(op and Data.get(op, "Clan") or nil)
			end
			if #l2 > 0 then lines[#lines + 1] = joinParts(l2) end
			local l3 = {}
			if V("esp.basedist", true) and dist then l3[#l3 + 1] = string.format("%dm", math.floor(dist)) end
			if V("esp.basepos", true) then
				local p = b.part.Position
				l3[#l3 + 1] = string.format("(%d, %d, %d)", math.floor(p.X), math.floor(p.Y), math.floor(p.Z))
			end
			if #l3 > 0 then lines[#lines + 1] = joinParts(l3) end
			local s = table.concat(lines, "\n")
			if s ~= e.last then e.txt.Text = s e.last = s end
			e.bb.Enabled = true
		end
	end
	for inst, e in pairs(ESP.bases) do
		if not seen[inst] then e.bb:Destroy() ESP.bases[inst] = nil end
	end
end

function ESP.clear(which)
	local t = (which == "players") and ESP.players or ESP.bases
	for k, e in pairs(t) do
		e.bb:Destroy()
		t[k] = nil
	end
end

function ESP.step()
	local lroot = localRoot()
	if V("esp.players", false) then
		local seen = {}
		for _, plr in ipairs(Players:GetPlayers()) do
			if plr ~= LocalPlayer then
				seen[plr] = true
				local e = ESP.players[plr]
				if not e then
					e = makeBillboard(96)
					ESP.players[plr] = e
				end
				ESP.updatePlayer(plr, e, lroot)
			end
		end
		for plr, e in pairs(ESP.players) do
			if not seen[plr] then e.bb:Destroy() ESP.players[plr] = nil end
		end
	end
	if V("esp.bases", false) then ESP.stepBases(lroot) end
end

function ESP.sync()
	local want = V("esp.players", false) or V("esp.bases", false)
	if want and not ESP.token then
		local token = {}
		ESP.token = token
		task.spawn(function()
			while ESP.token == token and Alive do
				local ok, err = pcall(ESP.step)
				if not ok then
					Log.add("ERRO", "ESP: " .. tostring(err))
					task.wait(2)
				end
				task.wait(V("esp.interval", 0.25))
			end
		end)
	elseif not want then
		ESP.token = nil
	end
	if not V("esp.players", false) then ESP.clear("players") end
	if not V("esp.bases", false) then ESP.clear("bases") end
end

Maid.add(Players.PlayerRemoving:Connect(function(p)
	local e = ESP.players[p]
	if e then e.bb:Destroy() ESP.players[p] = nil end
	Data.cache[p] = nil
end))

-------------------------------------------------------------------------------
-- Clan: auto spin com parada no cla alvo
-------------------------------------------------------------------------------
local Clan = { token = nil, done = 0, history = {}, last = nil }

local function parseTargets(s)
	local t = {}
	for part in string.gmatch(s or "", "[^,]+") do
		local x = string.lower((string.gsub(part, "^%s*(.-)%s*$", "%1")))
		if x ~= "" then t[#t + 1] = x end
	end
	return t
end

function Clan.refreshUI()
	if not Clan.infoLabel then return end
	Clan.infoLabel.Set(string.format("Spins enviados: %d | Cla atual: %s", Clan.done, fmt(Data.get(LocalPlayer, "Clan"))))
	local lines = {}
	for i = #Clan.history, math.max(1, #Clan.history - 9), -1 do lines[#lines + 1] = Clan.history[i] end
	Clan.histLabel.Set(#lines > 0 and table.concat(lines, "\n") or "Sem registros ainda.")
end

function Clan.stop()
	Clan.token = nil
end

function Clan.start()
	if Clan.token then return end
	if not Bindings.get("ClanSpin") then
		UI.status("Sem bind 'ClanSpin': capture em Dev > Remote Logger")
		if Flags["clan.auto"] then Flags["clan.auto"].Set(false, true) end
		return
	end
	local token = {}
	Clan.token = token
	Clan.done = 0
	task.spawn(function()
		local limit = V("clan.count", 0)
		local targets = parseTargets(V("clan.target", ""))
		while Clan.token == token and Alive do
			local cur = Data.get(LocalPlayer, "Clan")
			if cur ~= nil and cur ~= Clan.last then
				Clan.last = cur
				Clan.history[#Clan.history + 1] = os.date("%H:%M:%S") .. "  " .. tostring(cur)
				if #Clan.history > 100 then table.remove(Clan.history, 1) end
			end
			Clan.refreshUI()
			local hit = false
			if cur ~= nil then
				local lc = string.lower(tostring(cur))
				for _, t in ipairs(targets) do if lc == t then hit = true end end
			end
			if hit then UI.status("Cla alvo obtido: " .. tostring(cur)) break end
			if limit > 0 and Clan.done >= limit then UI.status("Quantidade de spins atingida") break end
			if V("clan.stopzero", false) then
				local s = tonumber(Data.get(LocalPlayer, "Spins"))
				if s and s <= 0 then UI.status("Spins = 0") break end
			end
			local ok, err = Bindings.fire("ClanSpin")
			if not ok then UI.status(tostring(err)) break end
			Clan.done = Clan.done + 1
			task.wait(V("clan.interval", 1))
		end
		if Clan.token == token then
			Clan.token = nil
			if Flags["clan.auto"] then Flags["clan.auto"].Set(false, true) end
		end
		Clan.refreshUI()
	end)
end

-------------------------------------------------------------------------------
-- Farm: ativa ProximityPrompt/ClickDetector cujo nome (ou do pai) contem a palavra-chave
-------------------------------------------------------------------------------
local RES = { "Madeira", "Pedra", "Ossos", "Corda", "Trigo", "Gravetos", "Saplings" }
local Farm = { token = nil, count = {} }
for _, r in ipairs(RES) do Farm.count[r] = 0 end

function Farm.refreshUI()
	if not Farm.label then return end
	local out = {}
	for _, r in ipairs(RES) do out[#out + 1] = string.format("%s: %d", r, Farm.count[r]) end
	Farm.label.Set("Ativacoes enviadas (nao confirma coleta)\n" .. table.concat(out, "  |  "))
end

function Farm.scan()
	local list, kws = {}, {}
	for _, r in ipairs(RES) do
		local k = Config.keywords[r]
		if V("farm." .. r, false) and k and k ~= "" then kws[#kws + 1] = { r, string.lower(k) } end
	end
	if #kws == 0 then return list end
	local n = 0
	for _, d in ipairs(workspace:GetDescendants()) do
		n = n + 1
		if n % 3000 == 0 then task.wait() end
		if d:IsA("ProximityPrompt") or d:IsA("ClickDetector") then
			local p = d.Parent
			local nm = string.lower(d.Name .. " " .. (p and p.Name or "") .. " " .. ((p and p.Parent) and p.Parent.Name or ""))
			for _, kw in ipairs(kws) do
				if string.find(nm, kw[2], 1, true) then list[#list + 1] = { inst = d, res = kw[1] } break end
			end
		end
	end
	return list
end

function Farm.start()
	if Farm.token then return end
	local token = {}
	Farm.token = token
	task.spawn(function()
		local cache, lastScan = {}, -1e9
		while Farm.token == token and Alive do
			if os.clock() - lastScan > V("farm.rescan", 10) then
				cache = Farm.scan()
				lastScan = os.clock()
				if #cache == 0 then UI.status("Farm: nenhum alvo (confira palavras-chave)") end
			end
			local lroot = localRoot()
			if lroot then
				local best, bestPart, bd
				for _, c in ipairs(cache) do
					if c.inst.Parent and V("farm." .. c.res, false) and not (c.inst:IsA("ProximityPrompt") and not c.inst.Enabled) then
						local part = partOf(c.inst.Parent)
						if part then
							local d = (part.Position - lroot.Position).Magnitude
							if d <= V("farm.radius", 200) and (not bd or d < bd) then best, bestPart, bd = c, part, d end
						end
					end
				end
				if best then
					local inst = best.inst
					local range = inst:IsA("ProximityPrompt") and inst.MaxActivationDistance or 32
					if V("farm.tp", true) and bd > range - 2 then
						lroot.CFrame = CFrame.new(bestPart.Position + Vector3.new(0, 3, 0))
						task.wait(0.15)
					end
					local fired = false
					if inst:IsA("ProximityPrompt") and type(fireproximityprompt) == "function" then
						fired = pcall(fireproximityprompt, inst)
					elseif inst:IsA("ClickDetector") and type(fireclickdetector) == "function" then
						fired = pcall(fireclickdetector, inst)
					else
						UI.status("Executor sem fireproximityprompt/fireclickdetector")
						break
					end
					if fired then Farm.count[best.res] = Farm.count[best.res] + 1 Farm.refreshUI() end
				end
			end
			task.wait(V("farm.delay", 0.5))
		end
		if Farm.token == token then
			Farm.token = nil
			if Flags["farm.on"] then Flags["farm.on"].Set(false, true) end
		end
	end)
end

function Farm.stop() Farm.token = nil end

-------------------------------------------------------------------------------
-- Movimento (WalkSpeed, JumpPower, Fly) e Teleporte
-------------------------------------------------------------------------------
local Move = { orig = {}, conns = {} }

function Move.apply()
	local h = localHumanoid()
	if not h then return end
	if V("move.ws", false) then
		if Move.orig.ws == nil then Move.orig.ws = h.WalkSpeed end
		local v = V("move.wsv", 16)
		if h.WalkSpeed ~= v then h.WalkSpeed = v end
	elseif Move.orig.ws ~= nil then
		h.WalkSpeed = Move.orig.ws
		Move.orig.ws = nil
	end
	if V("move.jp", false) then
		if Move.orig.jp == nil then Move.orig.jp = h.JumpPower end
		h.UseJumpPower = true
		local v = V("move.jpv", 50)
		if h.JumpPower ~= v then h.JumpPower = v end
	elseif Move.orig.jp ~= nil then
		h.JumpPower = Move.orig.jp
		Move.orig.jp = nil
	end
end

function Move.bind()
	for _, c in ipairs(Move.conns) do c:Disconnect() end
	Move.conns = {}
	Move.orig = {}
	local h = localHumanoid()
	if not h then return end
	Move.conns[1] = h:GetPropertyChangedSignal("WalkSpeed"):Connect(Move.apply)
	Move.conns[2] = h:GetPropertyChangedSignal("JumpPower"):Connect(Move.apply)
	Move.apply()
end
Maid.add(function() for _, c in ipairs(Move.conns) do c:Disconnect() end Move.conns = {} end)

local Fly = {}
function Fly.stop()
	if Fly.conn then Fly.conn:Disconnect() Fly.conn = nil end
	if Fly.parts then for _, p in ipairs(Fly.parts) do p:Destroy() end Fly.parts = nil end
	if Fly.hum and Fly.hum.Parent then Fly.hum.PlatformStand = false end
	Fly.hum = nil
end

function Fly.start()
	if Fly.conn then return end
	local hum, root = localHumanoid(), localRoot()
	if not (hum and root) then
		UI.status("Fly: sem personagem")
		if Flags["move.fly"] then Flags["move.fly"].Set(false, true) end
		return
	end
	local bv = new("BodyVelocity", { MaxForce = Vector3.new(1e6, 1e6, 1e6), Velocity = Vector3.new() }, root)
	local bg = new("BodyGyro", { MaxTorque = Vector3.new(1e6, 1e6, 1e6), P = 9e4, CFrame = root.CFrame }, root)
	Fly.parts = { bv, bg }
	Fly.hum = hum
	hum.PlatformStand = true
	Fly.conn = RunService.Heartbeat:Connect(function()
		local cam = workspace.CurrentCamera
		if not (root.Parent and hum.Parent and cam) then
			Fly.stop()
			if Flags["move.fly"] then Flags["move.fly"].Set(false, true) end
			return
		end
		local look = cam.CFrame.LookVector
		local dir = hum.MoveDirection
		local v = Vector3.new()
		if dir.Magnitude > 0.01 then
			local flat = Vector3.new(look.X, 0, look.Z)
			local y = 0
			if flat.Magnitude > 0.05 then y = (look.Y / flat.Magnitude) * dir:Dot(flat.Unit) end
			v = Vector3.new(dir.X, y, dir.Z)
			if v.Magnitude > 0 then v = v.Unit * math.min(1, dir.Magnitude) end
		end
		if UIS:IsKeyDown(Enum.KeyCode.Space) then v = v + Vector3.new(0, 1, 0) end
		if UIS:IsKeyDown(Enum.KeyCode.LeftControl) then v = v - Vector3.new(0, 1, 0) end
		bv.Velocity = v * V("move.flyspeed", 60)
		bg.CFrame = cam.CFrame
	end)
end

local function teleportTo(pos)
	local r = localRoot()
	if r then r.CFrame = CFrame.new(pos + Vector3.new(0, 3, 0)) else UI.status("Sem personagem") end
end

-------------------------------------------------------------------------------
-- Combate: Auto Attack / Auto Kill via binds capturados
-------------------------------------------------------------------------------
local Combat = { sent = 0 }

local function pickTarget(lroot)
	local sel = V("combat.target", "Mais proximo")
	local best, bd
	for _, p in ipairs(Players:GetPlayers()) do
		if p ~= LocalPlayer and p.Character and (sel == "Mais proximo" or p.Name == sel) then
			local h = p.Character:FindFirstChildOfClass("Humanoid")
			local r = p.Character:FindFirstChild("HumanoidRootPart")
			if h and r and h.Health > 0 then
				local d = (r.Position - lroot.Position).Magnitude
				if not bd or d < bd then best, bd = p, d end
			end
		end
	end
	return best
end

function Combat.run(mode, key)
	local tk = "token_" .. mode
	if Combat[tk] then return end
	local token = {}
	Combat[tk] = token
	task.spawn(function()
		while Combat[tk] == token and Alive do
			local lroot = localRoot()
			local go = lroot ~= nil
			if go and mode == "kill" then
				local t = pickTarget(lroot)
				local tr = t and t.Character and t.Character:FindFirstChild("HumanoidRootPart")
				if tr then
					local pos = (tr.CFrame * CFrame.new(0, 0, V("combat.dist", 3))).Position
					lroot.CFrame = CFrame.lookAt(pos, tr.Position)
				else
					go = false
				end
			end
			if go then
				local ok, err = Bindings.fire(V("combat.attack", ""))
				if ok then
					Combat.sent = Combat.sent + 1
					if Combat.label then Combat.label.Set("Ataques enviados: " .. Combat.sent) end
				else
					UI.status(tostring(err))
					break
				end
			end
			task.wait(V("combat.interval", 0.2))
		end
		if Combat[tk] == token then
			Combat[tk] = nil
			if Flags[key] then Flags[key].Set(false, true) end
		end
	end)
end
function Combat.stop(mode) Combat["token_" .. mode] = nil end

-------------------------------------------------------------------------------
-- Server utils
-------------------------------------------------------------------------------
local afkConn
local function setAntiAFK(on)
	if on and not afkConn then
		afkConn = LocalPlayer.Idled:Connect(function()
			pcall(function()
				VirtualUser:CaptureController()
				VirtualUser:ClickButton2(Vector2.new())
			end)
		end)
	elseif not on and afkConn then
		afkConn:Disconnect()
		afkConn = nil
	end
end
Maid.add(function() setAntiAFK(false) end)

local function rejoin()
	if #Players:GetPlayers() <= 1 then
		LocalPlayer:Kick("\nRejoining...")
		task.wait()
		TeleportService:Teleport(game.PlaceId, LocalPlayer)
	else
		TeleportService:TeleportToPlaceInstance(game.PlaceId, game.JobId, LocalPlayer)
	end
end

local function serverHop()
	local ok, body = pcall(function()
		return game:HttpGet("https://games.roblox.com/v1/games/" .. game.PlaceId .. "/servers/Public?sortOrder=Asc&limit=100")
	end)
	if not ok then Log.add("ERRO", "server hop: " .. tostring(body)) UI.status("Falha ao listar servidores") return end
	local dok, data = pcall(function() return HttpService:JSONDecode(body) end)
	if not (dok and type(data) == "table" and type(data.data) == "table") then UI.status("Resposta invalida") return end
	for _, s in ipairs(data.data) do
		if s.id ~= game.JobId and s.playing and s.maxPlayers and s.playing < s.maxPlayers then
			TeleportService:TeleportToPlaceInstance(game.PlaceId, s.id, LocalPlayer)
			return
		end
	end
	UI.status("Nenhum servidor disponivel")
end

-------------------------------------------------------------------------------
-- UI library (tema verde, layout do print: topo, abas, cards em 2 colunas, barra de status)
-------------------------------------------------------------------------------
local Theme = {
	bg = Color3.fromRGB(14, 16, 15), card = Color3.fromRGB(22, 26, 24), card2 = Color3.fromRGB(32, 38, 35),
	stroke = Color3.fromRGB(46, 56, 51), text = Color3.fromRGB(235, 240, 237), sub = Color3.fromRGB(140, 152, 146),
	accent = Color3.fromRGB(46, 204, 113),
}
local FONT, BOLD = Enum.Font.GothamMedium, Enum.Font.GothamBold

local function corner(o, r) return new("UICorner", { CornerRadius = UDim.new(0, r or 6) }, o) end
local function stroke(o, c)
	return new("UIStroke", { Color = c or Theme.stroke, Thickness = 1, ApplyStrokeMode = Enum.ApplyStrokeMode.Border }, o)
end
local function padding(o, l, t, r, b)
	return new("UIPadding", {
		PaddingLeft = UDim.new(0, l), PaddingTop = UDim.new(0, t), PaddingRight = UDim.new(0, r), PaddingBottom = UDim.new(0, b),
	}, o)
end
local function text(props, parent)
	props.BackgroundTransparency = 1
	props.Font = props.Font or FONT
	props.TextSize = props.TextSize or 12
	props.TextColor3 = props.TextColor3 or Theme.text
	props.TextXAlignment = props.TextXAlignment or Enum.TextXAlignment.Left
	return new("TextLabel", props, parent)
end

local function saved(key, default)
	local v = Config.flags[key]
	if v == nil or type(v) ~= type(default) then return default end
	return v
end

local Gui = new("ScreenGui", {
	Name = "DOOM" .. tostring(math.random(1000, 9999)), ResetOnSpawn = false,
	ZIndexBehavior = Enum.ZIndexBehavior.Sibling, IgnoreGuiInset = true, DisplayOrder = 999,
})
if syn and syn.protect_gui then pcall(syn.protect_gui, Gui) end
Gui.Parent = guiParent()
Maid.add(Gui)

local Main = new("Frame", {
	Name = "Main", AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.new(0.5, 0, 0.5, 0), Size = UDim2.fromOffset(580, 420),
	BackgroundColor3 = Theme.bg, BorderSizePixel = 0, Active = true,
}, Gui)
corner(Main, 10)
stroke(Main)
UI.panels[1] = Main
local Scale = new("UIScale", { Scale = 1 }, Main)

local Top = new("Frame", { Size = UDim2.new(1, 0, 0, 34), BackgroundTransparency = 1 }, Main)
text({ Text = "DOOM", Font = Enum.Font.GothamBlack, TextSize = 18, TextColor3 = Theme.accent, Position = UDim2.fromOffset(14, 0), Size = UDim2.fromOffset(60, 34) }, Top)
text({ Text = "Ninja Civilization", TextSize = 13, TextColor3 = Theme.sub, Position = UDim2.fromOffset(80, 0), Size = UDim2.fromOffset(200, 34) }, Top)
local MinBtn = new("TextButton", {
	Text = "-", Font = BOLD, TextSize = 16, TextColor3 = Theme.text, BackgroundColor3 = Theme.card2, AutoButtonColor = true,
	Position = UDim2.new(1, -36, 0, 5), Size = UDim2.fromOffset(26, 24), BorderSizePixel = 0,
}, Top)
corner(MinBtn, 5)
Maid.add(MinBtn.MouseButton1Click:Connect(function() Main.Visible = false end))

local TabBar = new("Frame", { Position = UDim2.fromOffset(0, 34), Size = UDim2.new(1, 0, 0, 28), BackgroundTransparency = 1 }, Main)
new("UIListLayout", { FillDirection = Enum.FillDirection.Horizontal, Padding = UDim.new(0, 2), SortOrder = Enum.SortOrder.LayoutOrder }, TabBar)
padding(TabBar, 6, 0, 6, 0)
new("Frame", { Position = UDim2.fromOffset(0, 62), Size = UDim2.new(1, 0, 0, 1), BackgroundColor3 = Theme.stroke, BorderSizePixel = 0 }, Main)

local Content = new("Frame", { Position = UDim2.fromOffset(0, 63), Size = UDim2.new(1, 0, 1, -85), BackgroundTransparency = 1, ClipsDescendants = true }, Main)

local StatusBar = new("Frame", { Position = UDim2.new(0, 0, 1, -22), Size = UDim2.new(1, 0, 0, 22), BackgroundColor3 = Theme.card, BorderSizePixel = 0 }, Main)
corner(StatusBar, 8)
local menuLbl = text({ Text = "Menu  " .. Config.menuKey, TextSize = 11, TextColor3 = Theme.sub, Position = UDim2.fromOffset(10, 0), Size = UDim2.fromOffset(130, 22) }, StatusBar)
UI.statusLabel = text({ Text = "", TextSize = 11, TextColor3 = Theme.accent, Position = UDim2.fromOffset(140, 0), Size = UDim2.new(1, -290, 1, 0), TextTruncate = Enum.TextTruncate.AtEnd }, StatusBar)
local perfLbl = text({ Text = "-- fps  -- ms", TextSize = 11, TextColor3 = Theme.sub, TextXAlignment = Enum.TextXAlignment.Right, Position = UDim2.new(1, -150, 0, 0), Size = UDim2.fromOffset(140, 22) }, StatusBar)

function UI.status(t)
	if not UI.statusLabel then return end
	UI.statusLabel.Text = tostring(t)
	local tk = {}
	UI.statusToken = tk
	task.delay(6, function()
		if UI.statusToken == tk and Alive then UI.statusLabel.Text = "" end
	end)
end

-- um unico handler global para arrastar janela e sliders
Maid.add(UIS.InputChanged:Connect(function(i)
	if i.UserInputType ~= Enum.UserInputType.MouseMovement and i.UserInputType ~= Enum.UserInputType.Touch then return end
	if UI.sliderFn then UI.sliderFn(i.Position.X) end
	local d = UI.win
	if d then
		local dx, dy = i.Position.X - d.x, i.Position.Y - d.y
		d.x, d.y = i.Position.X, i.Position.Y
		local before = Main.AbsolutePosition
		Main.Position = Main.Position + UDim2.fromOffset(dx, dy)
		local after = Main.AbsolutePosition
		local sx, sy = after.X - before.X, after.Y - before.Y
		local kx = (math.abs(dx) > 0.01 and math.abs(sx) > 0.01) and sx / dx or 1
		local ky = (math.abs(dy) > 0.01 and math.abs(sy) > 0.01) and sy / dy or 1
		local ex, ey = (dx - sx) / kx, (dy - sy) / ky
		if math.abs(ex) > 0.5 or math.abs(ey) > 0.5 then Main.Position = Main.Position + UDim2.fromOffset(ex, ey) end
	end
end))
Maid.add(UIS.InputEnded:Connect(function(i)
	if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
		UI.sliderFn = nil
		UI.win = nil
	end
end))
Maid.add(Top.InputBegan:Connect(function(i)
	if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
		UI.win = { x = i.Position.X, y = i.Position.Y }
	end
end))

-- botao flutuante (util no mobile)
local Float = new("TextButton", {
	Text = "D", Font = Enum.Font.GothamBlack, TextSize = 16, TextColor3 = Color3.fromRGB(10, 14, 12), BackgroundColor3 = Theme.accent,
	AnchorPoint = Vector2.new(0.5, 0), Position = UDim2.new(0.5, 0, 0, 44), Size = UDim2.fromOffset(34, 34), BorderSizePixel = 0,
}, Gui)
corner(Float, 17)
Maid.add(Float.MouseButton1Click:Connect(function() Main.Visible = not Main.Visible end))

local Column, Card = {}, {}
Column.__index = Column
Card.__index = Card

local function nextOrder(card)
	card.n = card.n + 1
	return card.n
end

function UI.Select(name)
	for n, t in pairs(UI.tabs) do
		local on = (n == name)
		t.page.Visible = on
		t.ul.Visible = on
		t.btn.TextColor3 = on and Theme.text or Theme.sub
	end
	UI.active = name
end

function UI.AddTab(name)
	local btn = new("TextButton", {
		Text = name, Font = FONT, TextSize = 13, TextColor3 = Theme.sub, BackgroundTransparency = 1, AutoButtonColor = false,
		AutomaticSize = Enum.AutomaticSize.X, Size = UDim2.new(0, 0, 1, 0), LayoutOrder = #UI.order + 1,
	}, TabBar)
	padding(btn, 8, 0, 8, 0)
	local ul = new("Frame", { Size = UDim2.new(1, 0, 0, 2), Position = UDim2.new(0, 0, 1, -2), BackgroundColor3 = Theme.accent, BorderSizePixel = 0, Visible = false }, btn)
	local page = new("Frame", { Size = UDim2.fromScale(1, 1), BackgroundTransparency = 1, Visible = false }, Content)
	local tab = { name = name, btn = btn, ul = ul, page = page }
	local function col(left)
		local sf = new("ScrollingFrame", {
			BackgroundTransparency = 1, BorderSizePixel = 0, ScrollBarThickness = 3, ScrollBarImageColor3 = Theme.accent,
			AutomaticCanvasSize = Enum.AutomaticSize.Y, CanvasSize = UDim2.new(), Size = UDim2.new(0.5, -12, 1, -10),
			Position = left and UDim2.new(0, 8, 0, 6) or UDim2.new(0.5, 4, 0, 6),
		}, page)
		new("UIListLayout", { Padding = UDim.new(0, 8), SortOrder = Enum.SortOrder.LayoutOrder }, sf)
		padding(sf, 0, 0, 6, 8)
		return setmetatable({ frame = sf, n = 0 }, Column)
	end
	tab.left, tab.right = col(true), col(false)
	Maid.add(btn.MouseButton1Click:Connect(function() UI.Select(name) end))
	UI.tabs[name] = tab
	UI.order[#UI.order + 1] = name
	if not UI.active then UI.Select(name) end
	return tab
end

function Column:Card(title)
	self.n = self.n + 1
	local f = new("Frame", {
		Size = UDim2.new(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y, BackgroundColor3 = Theme.card,
		BackgroundTransparency = Main.BackgroundTransparency, BorderSizePixel = 0, LayoutOrder = self.n,
	}, self.frame)
	corner(f, 8)
	stroke(f)
	UI.panels[#UI.panels + 1] = f
	padding(f, 10, 8, 10, 10)
	new("UIListLayout", { Padding = UDim.new(0, 6), SortOrder = Enum.SortOrder.LayoutOrder }, f)
	text({ Text = title, Font = BOLD, TextSize = 13, Size = UDim2.new(1, 0, 0, 18), LayoutOrder = 0 }, f)
	return setmetatable({ body = f, n = 0 }, Card)
end

function Card:Toggle(label, key, default, cb, opts)
	opts = opts or {}
	local persist = opts.persist == true
	local state = default or false
	if persist then state = saved(key, state) end
	local row = new("TextButton", { Size = UDim2.new(1, 0, 0, 24), BackgroundTransparency = 1, Text = "", AutoButtonColor = false, LayoutOrder = nextOrder(self) }, self.body)
	local box = new("Frame", { Size = UDim2.fromOffset(16, 16), Position = UDim2.new(0, 0, 0.5, -8), BackgroundColor3 = Theme.card2, BorderSizePixel = 0 }, row)
	corner(box, 4)
	stroke(box)
	text({ Text = label, Position = UDim2.fromOffset(24, 0), Size = UDim2.new(1, -24 - (opts.hint and 36 or 0), 1, 0) }, row)
	if opts.hint then
		text({ Text = opts.hint, TextSize = 11, TextColor3 = Theme.sub, TextXAlignment = Enum.TextXAlignment.Right, Position = UDim2.new(1, -36, 0, 0), Size = UDim2.fromOffset(36, 24) }, row)
	end
	local ctl = { default = default or false, action = opts.action }
	local function render() box.BackgroundColor3 = state and Theme.accent or Theme.card2 end
	function ctl.Set(v, silent)
		state = v and true or false
		render()
		if persist then Config.flags[key] = state end
		if cb and not silent then safe("toggle:" .. key, cb, state) end
	end
	function ctl.Get() return state end
	Maid.add(row.MouseButton1Click:Connect(function() ctl.Set(not state) end))
	render()
	Flags[key] = ctl
	if state and cb then safe("toggle:" .. key, cb, state) end
	return ctl
end

function Card:Slider(label, key, min, max, default, cb, opts)
	opts = opts or {}
	local step = opts.step or 1
	local persist = opts.persist ~= false
	local value = default
	if persist then value = saved(key, default) end
	local row = new("Frame", { Size = UDim2.new(1, 0, 0, 36), BackgroundTransparency = 1, LayoutOrder = nextOrder(self) }, self.body)
	text({ Text = label, Size = UDim2.new(0.7, 0, 0, 16) }, row)
	local vl = text({ TextColor3 = Theme.accent, TextXAlignment = Enum.TextXAlignment.Right, Position = UDim2.new(0.7, 0, 0, 0), Size = UDim2.new(0.3, 0, 0, 16) }, row)
	local hit = new("TextButton", { Text = "", BackgroundTransparency = 1, Position = UDim2.fromOffset(0, 18), Size = UDim2.new(1, 0, 0, 16), AutoButtonColor = false }, row)
	local bar = new("Frame", { Position = UDim2.new(0, 0, 0.5, -3), Size = UDim2.new(1, 0, 0, 6), BackgroundColor3 = Theme.card2, BorderSizePixel = 0 }, hit)
	corner(bar, 3)
	local fill = new("Frame", { Size = UDim2.new(0, 0, 1, 0), BackgroundColor3 = Theme.accent, BorderSizePixel = 0 }, bar)
	corner(fill, 3)
	local ctl = { default = default }
	function ctl.Set(v, silent)
		v = tonumber(v) or default
		v = clamp(math.floor((v - min) / step + 0.5) * step + min, min, max)
		v = math.floor(v * 10000 + 0.5) / 10000
		value = v
		fill.Size = UDim2.new((v - min) / (max - min), 0, 1, 0)
		vl.Text = (step < 1 and string.format("%.2f", v) or tostring(v)) .. (opts.suffix or "")
		if persist then Config.flags[key] = v end
		if cb and not silent then safe("slider:" .. key, cb, v) end
	end
	function ctl.Get() return value end
	local function fromX(x)
		local rel = clamp((x - bar.AbsolutePosition.X) / math.max(bar.AbsoluteSize.X, 1), 0, 1)
		ctl.Set(min + (max - min) * rel)
	end
	Maid.add(hit.InputBegan:Connect(function(i)
		if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
			UI.sliderFn = fromX
			fromX(i.Position.X)
		end
	end))
	ctl.Set(value, true)
	Flags[key] = ctl
	if cb then safe("slider:" .. key, cb, value) end
	return ctl
end

function Card:Dropdown(label, key, options, default, cb, opts)
	opts = opts or {}
	local persist = opts.persist ~= false
	local cur = default
	if persist then cur = saved(key, default) end
	local list = options
	local box = new("Frame", { Size = UDim2.new(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y, BackgroundTransparency = 1, LayoutOrder = nextOrder(self) }, self.body)
	new("UIListLayout", { Padding = UDim.new(0, 3), SortOrder = Enum.SortOrder.LayoutOrder }, box)
	local head = new("TextButton", { Size = UDim2.new(1, 0, 0, 26), BackgroundColor3 = Theme.card2, Text = "", AutoButtonColor = false, BorderSizePixel = 0, LayoutOrder = 1 }, box)
	corner(head, 5)
	stroke(head)
	text({ Text = label, Position = UDim2.fromOffset(8, 0), Size = UDim2.new(0.4, 0, 1, 0) }, head)
	local val = text({ TextXAlignment = Enum.TextXAlignment.Right, Position = UDim2.new(0.4, 0, 0, 0), Size = UDim2.new(0.6, -24, 1, 0), TextTruncate = Enum.TextTruncate.AtEnd }, head)
	text({ Text = "v", TextColor3 = Theme.accent, TextXAlignment = Enum.TextXAlignment.Center, Position = UDim2.new(1, -18, 0, 0), Size = UDim2.fromOffset(14, 26) }, head)
	local lf = new("ScrollingFrame", {
		Size = UDim2.new(1, 0, 0, 0), BackgroundColor3 = Theme.card2, BorderSizePixel = 0, Visible = false, LayoutOrder = 2,
		ScrollBarThickness = 3, ScrollBarImageColor3 = Theme.accent, AutomaticCanvasSize = Enum.AutomaticSize.Y, CanvasSize = UDim2.new(),
	}, box)
	corner(lf, 5)
	new("UIListLayout", { SortOrder = Enum.SortOrder.LayoutOrder }, lf)
	local ctl = { default = default }
	function ctl.Set(v, silent)
		cur = v
		val.Text = (v ~= nil) and tostring(v) or "-"
		if persist and v ~= nil then Config.flags[key] = v end
		if cb and not silent then safe("dropdown:" .. tostring(key), cb, v) end
	end
	function ctl.Get() return cur end
	local function rebuild()
		for _, c in ipairs(lf:GetChildren()) do if c:IsA("TextButton") then c:Destroy() end end
		for i, o in ipairs(list) do
			local b = new("TextButton", {
				Text = tostring(o), Font = FONT, TextSize = 12, TextColor3 = Theme.text, BackgroundTransparency = 1, Size = UDim2.new(1, -4, 0, 22),
				AutoButtonColor = true, LayoutOrder = i,
			}, lf)
			b.MouseButton1Click:Connect(function() ctl.Set(o) lf.Visible = false end)
		end
		lf.Size = UDim2.new(1, 0, 0, math.min(#list, 5) * 22)
	end
	function ctl.SetOptions(newList) list = newList rebuild() end
	Maid.add(head.MouseButton1Click:Connect(function() lf.Visible = not lf.Visible end))
	rebuild()
	ctl.Set(cur, true)
	if key then Flags[key] = ctl end
	if cb and cur ~= nil then safe("dropdown:" .. tostring(key), cb, cur) end
	return ctl
end

function Card:Input(label, key, default, cb, opts)
	opts = opts or {}
	local persist = opts.persist ~= false and key ~= nil
	local cur = default
	if persist then cur = saved(key, default) end
	local row = new("Frame", { Size = UDim2.new(1, 0, 0, 26), BackgroundTransparency = 1, LayoutOrder = nextOrder(self) }, self.body)
	text({ Text = label, Size = UDim2.new(0.5, -4, 1, 0), TextWrapped = true }, row)
	local box = new("TextBox", {
		Text = tostring(cur), PlaceholderText = opts.placeholder or "", PlaceholderColor3 = Theme.sub, Font = FONT, TextSize = 12, TextColor3 = Theme.text,
		BackgroundColor3 = Theme.card2, BorderSizePixel = 0, ClearTextOnFocus = false, TextTruncate = Enum.TextTruncate.AtEnd,
		Position = UDim2.new(0.5, 0, 0, 0), Size = UDim2.new(0.5, 0, 1, 0),
	}, row)
	corner(box, 5)
	stroke(box)
	local ctl = { default = default }
	function ctl.Set(v, silent)
		cur = v
		box.Text = tostring(v)
		if persist then Config.flags[key] = v end
		if cb and not silent then safe("input:" .. tostring(key or label), cb, v) end
	end
	function ctl.Get() return cur end
	Maid.add(box.FocusLost:Connect(function()
		if opts.numeric then
			local n = tonumber(box.Text)
			if n then
				if opts.min then n = math.max(opts.min, n) end
				if opts.max then n = math.min(opts.max, n) end
				ctl.Set(n)
			else
				box.Text = tostring(cur)
			end
		else
			ctl.Set(box.Text)
		end
	end))
	if key then Flags[key] = ctl end
	if cb and persist and cur ~= default then safe("input:" .. tostring(key), cb, cur) end
	return ctl
end

function Card:Button(label, cb)
	local b = new("TextButton", {
		Text = label, Font = FONT, TextSize = 12, TextColor3 = Theme.text, BackgroundColor3 = Theme.card2, AutoButtonColor = true,
		Size = UDim2.new(1, 0, 0, 28), BorderSizePixel = 0, LayoutOrder = nextOrder(self),
	}, self.body)
	corner(b, 5)
	stroke(b)
	Maid.add(b.MouseButton1Click:Connect(function() safe("button:" .. label, cb) end))
	return b
end

function Card:Label(t, color)
	local l = text({
		Text = t, TextColor3 = color or Theme.sub, Size = UDim2.new(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y,
		TextWrapped = true, TextYAlignment = Enum.TextYAlignment.Top, LayoutOrder = nextOrder(self),
	}, self.body)
	return { Set = function(s) l.Text = s end, inst = l }
end

function Card:Info(label)
	local row = new("Frame", { Size = UDim2.new(1, 0, 0, 18), BackgroundTransparency = 1, LayoutOrder = nextOrder(self) }, self.body)
	text({ Text = label, TextColor3 = Theme.sub, Size = UDim2.new(0.4, 0, 1, 0) }, row)
	local v = text({ Text = "N/A", TextXAlignment = Enum.TextXAlignment.Right, Position = UDim2.new(0.4, 0, 0, 0), Size = UDim2.new(0.6, 0, 1, 0), TextTruncate = Enum.TextTruncate.AtEnd }, row)
	return { Set = function(s) v.Text = s end }
end

-------------------------------------------------------------------------------
-- Panic / Unload / atalhos
-------------------------------------------------------------------------------
local function Panic()
	for _, ctl in pairs(Flags) do
		if ctl.action then pcall(ctl.Set, false) end
	end
	UI.status("Processos interrompidos")
end

local function Unload()
	Alive = false
	pcall(Panic)
	pcall(saveConfig)
	Logger.on = false
	ESP.token = nil
	pcall(ESP.clear, "players")
	pcall(ESP.clear, "bases")
	Fly.stop()
	Maid.clean()
	if genv.DOOM_HUB and genv.DOOM_HUB.Unload == Unload then genv.DOOM_HUB = nil end
end
genv.DOOM_HUB = { Unload = Unload, Version = VERSION }

local function flip(key)
	local c = Flags[key]
	if c then c.Set(not c.Get()) end
end

Maid.add(UIS.InputBegan:Connect(function(input)
	if input.UserInputType ~= Enum.UserInputType.Keyboard then return end
	if UIS:GetFocusedTextBox() then return end
	local kn = input.KeyCode.Name
	if kn == Config.menuKey then
		Main.Visible = not Main.Visible
		if not Main.Visible then safe("save", saveConfig) end
	elseif kn == "F3" then flip("esp.players")
	elseif kn == "F4" then flip("move.fly")
	elseif kn == "End" then Panic() end
end))

-------------------------------------------------------------------------------
-- Montagem das abas
-------------------------------------------------------------------------------
local TabHome = UI.AddTab("Home")
local TabClan = UI.AddTab("Clan")
local TabFarm = UI.AddTab("Farm")
local TabCombat = UI.AddTab("Combat")
local TabEyes = UI.AddTab("Eyes")
local TabESP = UI.AddTab("ESP")
local TabMisc = UI.AddTab("Misc")
local TabDev = UI.AddTab("Dev")

local Refreshers = {}
local function playerNames(includeSelf, withNearest)
	local t = {}
	if withNearest then t[1] = "Mais proximo" end
	for _, p in ipairs(Players:GetPlayers()) do
		if includeSelf or p ~= LocalPlayer then t[#t + 1] = p.Name end
	end
	return t
end
local function onRoster() for _, f in ipairs(Refreshers) do safe("roster", f) end end
Maid.add(Players.PlayerAdded:Connect(onRoster))
Maid.add(Players.PlayerRemoving:Connect(function() task.defer(onRoster) end))

-- HOME ----------------------------------------------------------------------
local Home = { rows = {} }
do
	local c = TabHome.left:Card("Perfil")
	Home.name = c:Info("Jogador")
	local order = { { "Clan", "Cla" }, { "Village", "Vila" }, { "Rank", "Cargo" }, { "Kage", "Kage da vila" }, { "Age", "Idade" }, { "XP", "XP" }, { "Spins", "Spins" }, { "Eyes", "Olhos equipados" } }
	for _, o in ipairs(order) do Home.rows[o[1]] = c:Info(o[2]) end
	local n = TabHome.right:Card("Sobre")
	n:Label("Valores lidos por nome (heuristica) a partir dos dados do seu jogador. Se algum campo estiver errado ou N/A, defina o caminho exato em Dev > Campos do perfil.")
	n:Label("Versao " .. VERSION)
end
local function refreshHome()
	Home.name.Set(LocalPlayer.DisplayName .. " (@" .. LocalPlayer.Name .. ")")
	for field, row in pairs(Home.rows) do row.Set(fmt(Data.get(LocalPlayer, field))) end
end

-- CLAN ----------------------------------------------------------------------
do
	local c = TabClan.left:Card("Auto Roll de cla")
	c:Toggle("Auto Spin", "clan.auto", false, function(on) if on then Clan.start() else Clan.stop() end end, { action = true })
	c:Input("Cla alvo (virgula = varios)", "clan.target", "", nil, { placeholder = "nome exato" })
	c:Input("Qtd. de spins (0 = sem limite)", "clan.count", 0, nil, { numeric = true, min = 0 })
	c:Slider("Intervalo entre spins", "clan.interval", 0.2, 5, 1, nil, { step = 0.1, suffix = "s" })
	c:Toggle("Parar quando Spins = 0", "clan.stopzero", false, nil, { persist = true })
	Clan.infoLabel = c:Label("Spins enviados: 0")
	c:Label("Requer o bind 'ClanSpin' (Dev > Remote Logger).")
	local h = TabClan.right:Card("Historico de cla")
	Clan.histLabel = h:Label("Sem registros ainda.", Theme.text)
	h:Button("Limpar historico", function() Clan.history = {} Clan.last = nil Clan.refreshUI() end)
	local p = TabClan.right:Card("Raridade, probabilidades e rebirth")
	p:Label("Indisponivel: o jogo nao forneceu tabela de raridade/probabilidade nem a mecanica de rebirth de cla, entao nada foi inventado. Se voce tiver esses dados, envie.")
end

-- FARM ----------------------------------------------------------------------
do
	local c = TabFarm.left:Card("Auto Farm de recursos")
	c:Toggle("Auto Farm", "farm.on", false, function(on) if on then Farm.start() else Farm.stop() end end, { action = true })
	for _, r in ipairs(RES) do c:Toggle(r, "farm." .. r, false, nil, { persist = true }) end
	c:Slider("Raio de busca", "farm.radius", 20, 1000, 200, nil, { suffix = " st" })
	c:Slider("Intervalo", "farm.delay", 0.1, 3, 0.5, nil, { step = 0.1, suffix = "s" })
	c:Slider("Reescanear a cada", "farm.rescan", 3, 60, 10, nil, { suffix = "s" })
	c:Toggle("Teleportar ate o recurso", "farm.tp", true, nil, { persist = true })
	Farm.label = c:Label("")
	Farm.refreshUI()
	local k = TabFarm.right:Card("Palavras-chave (nome do objeto)")
	k:Label("Texto que aparece no nome do ProximityPrompt/ClickDetector ou do objeto pai. Descubra em Dev > Escanear Workspace.")
	for _, r in ipairs(RES) do
		k:Input(r, nil, Config.keywords[r] or "", function(t) Config.keywords[r] = t end, { persist = false })
	end
	local n = TabFarm.right:Card("Nao implementado")
	n:Label("Deposito automatico, uso de armazem/baus, limite de inventario e Auto Farm de producao (kunai, armadura, espada) dependem de remotes e dados do jogo que nao foram informados. Para fabricar, use Eyes > Fabricacao com um bind capturado.")
end

-- COMBAT --------------------------------------------------------------------
local tpPlayerDD, tpBaseDD, targetDD, attackDD
local function attackOptions()
	local t = {}
	for name in pairs(Config.bindings) do
		if string.sub(name, 1, 6) == "Attack" then t[#t + 1] = name end
	end
	table.sort(t)
	if #t == 0 then t = { "(nenhum bind)" } end
	return t
end
function Combat.refreshOptions()
	if attackDD then
		attackDD.SetOptions(attackOptions())
		local cur = attackDD.Get()
		local opts = attackOptions()
		local found = false
		for _, o in ipairs(opts) do if o == cur then found = true end end
		if not found then attackDD.Set(opts[1]) end
	end
end

do
	local c = TabCombat.left:Card("Combate")
	targetDD = c:Dropdown("Alvo", "combat.target", playerNames(false, true), "Mais proximo", nil, { persist = false })
	attackDD = c:Dropdown("Ataque (bind)", "combat.attack", attackOptions(), attackOptions()[1], nil, { persist = false })
	c:Slider("Intervalo de ataque", "combat.interval", 0.05, 2, 0.2, nil, { step = 0.05, suffix = "s" })
	c:Slider("Distancia ao alvo (Auto Kill)", "combat.dist", 1, 10, 3, nil, { suffix = " st" })
	c:Toggle("Auto Attack", "combat.aa", false, function(on) if on then Combat.run("attack", "combat.aa") else Combat.stop("attack") end end, { action = true })
	c:Toggle("Auto Kill (teleporta ate o alvo + ataca)", "combat.ak", false, function(on) if on then Combat.run("kill", "combat.ak") else Combat.stop("kill") end end, { action = true })
	Combat.label = c:Label("Ataques enviados: 0")
	c:Button("Zerar contador", function() Combat.sent = 0 Combat.label.Set("Ataques enviados: 0") end)
	c:Label("Repete exatamente os argumentos capturados do bind (nao calcula dano nem mira).")
	Refreshers[#Refreshers + 1] = function() targetDD.SetOptions(playerNames(false, true)) end

	local m = TabCombat.right:Card("Movimento")
	m:Toggle("WalkSpeed", "move.ws", false, function() Move.apply() end, { action = true })
	m:Slider("Valor", "move.wsv", 8, 200, 16, function() Move.apply() end)
	m:Toggle("JumpPower", "move.jp", false, function() Move.apply() end, { action = true })
	m:Slider("Valor ", "move.jpv", 20, 300, 50, function() Move.apply() end)
	m:Toggle("Fly", "move.fly", false, function(on) if on then Fly.start() else Fly.stop() end end, { action = true, hint = "F4" })
	m:Slider("Velocidade de voo", "move.flyspeed", 10, 300, 60)
	m:Label("Fly: Espaco sobe, Ctrl esquerdo desce; segue a camera.")

	local t = TabCombat.right:Card("Teleporte")
	tpPlayerDD = t:Dropdown("Jogador", "tp.player", playerNames(false, false), nil, nil, { persist = false })
	t:Button("Teleportar para o jogador", function()
		local p = Players:FindFirstChild(tpPlayerDD.Get() or "")
		local r = p and p.Character and p.Character:FindFirstChild("HumanoidRootPart")
		if r then teleportTo(r.Position) else UI.status("Jogador indisponivel") end
	end)
	Refreshers[#Refreshers + 1] = function() tpPlayerDD.SetOptions(playerNames(false, false)) end
	local baseMap = {}
	tpBaseDD = t:Dropdown("Base", "tp.base", { "(atualize)" }, nil, nil, { persist = false })
	t:Button("Atualizar lista de bases", function()
		local list, ok = ESP.baseList()
		if not ok then UI.status("Defina a pasta de bases em ESP > ESP Bases") return end
		baseMap = {}
		local names = {}
		for _, b in ipairs(list) do
			local label = b.name
			local n = 2
			while baseMap[label] do label = b.name .. " (" .. n .. ")" n = n + 1 end
			baseMap[label] = b.part
			names[#names + 1] = label
		end
		table.sort(names)
		tpBaseDD.SetOptions(#names > 0 and names or { "(vazio)" })
	end)
	t:Button("Teleportar para a base", function()
		local part = baseMap[tpBaseDD.Get() or ""]
		if part and part.Parent then teleportTo(part.Position) else UI.status("Atualize e escolha uma base") end
	end)
end

-- EYES ----------------------------------------------------------------------
do
	local c = TabEyes.left:Card("Olhos de jogadores")
	local eyesRows = { c:Info("Olho"), c:Info("Cla"), c:Info("Vila") }
	local eyesDD
	local function refreshEyes()
		local p = Players:FindFirstChild(eyesDD.Get() or "")
		if not p then for _, r in ipairs(eyesRows) do r.Set("N/A") end return end
		eyesRows[1].Set(fmt(Data.get(p, "Eyes")))
		eyesRows[2].Set(fmt(Data.get(p, "Clan")))
		eyesRows[3].Set(fmt(Data.get(p, "Village")))
	end
	eyesDD = c:Dropdown("Jogador", "eyes.player", playerNames(true, false), LocalPlayer.Name, refreshEyes, { persist = false })
	c:Button("Atualizar", refreshEyes)
	Refreshers[#Refreshers + 1] = function() eyesDD.SetOptions(playerNames(true, false)) end
	c:Label("Progresso/evolucao do Sharingan, raridade e requisitos de desbloqueio: dados do jogo nao informados, nao implementado.")

	local f = TabEyes.right:Card("Fabricacao")
	local items = { ["Zabuza Sword"] = "Craft_Zabuza", ["Madara Sword"] = "Craft_Madara", ["Kisame Sword"] = "Craft_Kisame", ["Katana"] = "Craft_Katana", ["Kunai"] = "Craft_Kunai", ["Armadura"] = "Craft_Armadura" }
	local names = { "Zabuza Sword", "Madara Sword", "Kisame Sword", "Katana", "Kunai", "Armadura" }
	local dd = f:Dropdown("Item", "craft.item", names, names[1], nil, { persist = false })
	local st = f:Label("")
	f:Button("Fabricar (usa o bind do item)", function()
		local bind = items[dd.Get() or ""]
		local ok, err = Bindings.fire(bind)
		st.Set(ok and ("Enviado: " .. bind) or tostring(err))
	end)
	f:Label("Requisitos, materiais e progresso de fabricacao: nao informados. A fabricacao so funciona depois que voce captura o remote do item em Dev.")
end

-- ESP -----------------------------------------------------------------------
do
	local p = TabESP.left:Card("ESP Players")
	p:Toggle("ESP Players", "esp.players", false, function() ESP.sync() end, { action = true, hint = "F3" })
	p:Toggle("Mostrar nomes", "esp.name", true, nil, { persist = true })
	p:Toggle("Mostrar clas", "esp.clan", true, nil, { persist = true })
	p:Toggle("Mostrar olhos", "esp.eyes", true, nil, { persist = true })
	p:Toggle("Mostrar vida", "esp.hp", true, nil, { persist = true })
	p:Toggle("Mostrar idade", "esp.age", true, nil, { persist = true })
	p:Toggle("Mostrar distancia", "esp.dist", true, nil, { persist = true })
	p:Toggle("Mostrar vila", "esp.village", true, nil, { persist = true })
	p:Toggle("Mostrar base", "esp.base", false, nil, { persist = true })
	p:Toggle("Mostrar posicao", "esp.pos", false, nil, { persist = true })
	local b = TabESP.right:Card("ESP Bases")
	b:Toggle("ESP Bases", "esp.bases", false, function(on)
		if on and not resolveFromGame(Config.basesPath) then UI.status("Defina a pasta de bases (caminho) primeiro") end
		ESP.sync()
	end, { action = true })
	b:Input("Pasta das bases", nil, Config.basesPath, function(t) Config.basesPath = t ESP.clear("bases") end, { persist = false, placeholder = "ex.: Workspace.NomeDaPasta" })
	b:Toggle("Mostrar dono", "esp.baseowner", true, nil, { persist = true })
	b:Toggle("Mostrar cla do dono", "esp.baseclan", true, nil, { persist = true })
	b:Toggle("Mostrar distancia", "esp.basedist", true, nil, { persist = true })
	b:Toggle("Mostrar localizacao", "esp.basepos", true, nil, { persist = true })
	b:Slider("Distancia max. (bases)", "esp.basemax", 200, 10000, 3000, nil, { step = 100, suffix = " st" })
	local s = TabESP.right:Card("Desempenho")
	s:Slider("Distancia max. (players)", "esp.maxdist", 50, 5000, 1500, nil, { step = 50, suffix = " st" })
	s:Slider("Frequencia de atualizacao", "esp.interval", 0.1, 1, 0.25, nil, { step = 0.05, suffix = "s" })
	s:Label("Dono da base e campos de perfil sao lidos por nome (heuristica); o que nao for encontrado aparece como N/A.")
end

-- MISC ----------------------------------------------------------------------
do
	local ui = TabMisc.left:Card("Interface")
	ui:Input("Tecla do menu (KeyCode)", nil, Config.menuKey, function(t)
		if Enum.KeyCode[t] ~= nil then Config.menuKey = t menuLbl.Text = "Menu  " .. t else UI.status("KeyCode invalido") end
	end, { persist = false })
	local vs = workspace.CurrentCamera and workspace.CurrentCamera.ViewportSize.X or 1000
	ui:Slider("Escala", "misc.scale", 0.6, 1.4, clamp(vs / 760, 0.6, 1), function(v) Scale.Scale = v end, { step = 0.05 })
	ui:Slider("Transparencia", "misc.alpha", 0, 0.6, 0, function(v) for _, f in ipairs(UI.panels) do f.BackgroundTransparency = v end end, { step = 0.05 })
	ui:Slider("Atualizacao do Home", "misc.refresh", 0.25, 5, 1, nil, { step = 0.25, suffix = "s" })
	ui:Button("Salvar configuracoes", function() UI.status(saveConfig() and "Configuracoes salvas" or "Nao foi possivel salvar") end)
	ui:Button("Restaurar padroes", function()
		for _, ctl in pairs(Flags) do
			if ctl.default ~= nil then pcall(ctl.Set, ctl.default) end
		end
		saveConfig()
		UI.status("Padroes restaurados")
	end)
	ui:Label("Atalhos: menu (tecla acima), F3 ESP Players, F4 Fly, End = parar tudo.")

	local sv = TabMisc.right:Card("Servidor")
	sv:Toggle("Anti AFK", "misc.afk", false, setAntiAFK, { persist = true })
	sv:Button("Server hop", function() task.spawn(serverHop) end)
	sv:Button("Rejoin", function() task.spawn(rejoin) end)
	local lg = TabMisc.right:Card("Logs de erros")
	local logLbl = lg:Label("Sem erros.")
	Log.onChange = function()
		local n = #Log.lines
		local out = {}
		for i = math.max(1, n - 7), n do out[#out + 1] = Log.lines[i] end
		logLbl.Set(#out > 0 and table.concat(out, "\n") or "Sem erros.")
	end
	lg:Button("Limpar logs", function() Log.lines = {} logLbl.Set("Sem erros.") end)
	local em = TabMisc.right:Card("Emergencia")
	em:Button("PARAR TUDO", Panic)
	em:Button("Descarregar hub", Unload)
end

-- DEV -----------------------------------------------------------------------
do
	local rl = TabDev.left:Card("Remote Logger")
	rl:Toggle("Gravar remotes", "dev.log", false, function(on)
		if on and not Logger.hook() then
			UI.status("Executor sem hookmetamethod/getnamecallmethod")
			Flags["dev.log"].Set(false, true)
			return
		end
		Logger.on = on
	end, { action = true })
	local seenDD = rl:Dropdown("Remotes vistos", "dev.seen", { "(vazio)" }, nil, nil, { persist = false })
	local prev = rl:Label("Faca a acao no jogo (girar cla, atacar...), clique em Atualizar e escolha o remote.")
	local labelToPath = {}
	local function refreshSeen()
		local names = {}
		labelToPath = {}
		for _, path in ipairs(Logger.order) do
			local e = Logger.seen[path]
			local label = string.format("%s x%d", path, e.count)
			labelToPath[label] = path
			names[#names + 1] = label
		end
		seenDD.SetOptions(#names > 0 and names or { "(vazio)" })
	end
	rl:Button("Atualizar lista", refreshSeen)
	rl:Button("Mostrar ultimo call do selecionado", function()
		local path = labelToPath[seenDD.Get() or ""]
		local e = path and Logger.seen[path]
		prev.Set(e and (e.class .. " | " .. preview(e.last)) or "Selecione um remote")
	end)
	rl:Button("Limpar remotes vistos", function() Logger.seen = {} Logger.order = {} refreshSeen() end)

	local bd = TabDev.left:Card("Vincular remote a uma funcao")
	local bnames = { "ClanSpin", "Attack1", "Attack2", "Attack3", "Craft_Zabuza", "Craft_Madara", "Craft_Kisame", "Craft_Katana", "Craft_Kunai", "Craft_Armadura" }
	local bindDD = bd:Dropdown("Vincular como", "dev.bindname", bnames, bnames[1], nil, { persist = false })
	local listLbl
	local function bindsText()
		local names = {}
		for n in pairs(Config.bindings) do names[#names + 1] = n end
		table.sort(names)
		if #names == 0 then return "Nenhum bind configurado." end
		local out = {}
		for _, n in ipairs(names) do
			local b = Config.bindings[n]
			out[#out + 1] = string.format("%s -> %s (%s, %d args)", n, b.path, b.class, b.n)
		end
		return table.concat(out, "\n")
	end
	bd:Button("Vincular ultimo call do remote selecionado", function()
		local path = labelToPath[seenDD.Get() or ""]
		local e = path and Logger.seen[path]
		if not (e and e.last) then UI.status("Escolha um remote com chamada gravada") return end
		local args = {}
		for i = 1, e.last.n do args[i] = e.last[i] end
		local name = bindDD.Get()
		Config.bindings[name] = { path = e.path, class = e.class, n = e.last.n, args = args }
		BindInst[name] = nil
		listLbl.Set(bindsText())
		Combat.refreshOptions()
		UI.status("Bind " .. name .. " criado" .. (isPrim(args, e.last.n) and "" or " (args com Instances: nao persiste no arquivo)"))
	end)
	bd:Button("Remover bind selecionado", function()
		Config.bindings[bindDD.Get()] = nil
		listLbl.Set(bindsText())
		Combat.refreshOptions()
	end)
	listLbl = bd:Label(bindsText())

	local sc = TabDev.right:Card("Escanear")
	local scanOut = sc:Label("")
	local function show(lines)
		local n = #lines
		local shown = {}
		for i = 1, math.min(n, 80) do shown[i] = lines[i] end
		scanOut.Set(n > 0 and table.concat(shown, "\n") or "(nada encontrado)")
		print("[DOOM] scan:\n" .. table.concat(lines, "\n"))
	end
	sc:Button("Escanear meu jogador (atributos/valores)", function()
		local out = {}
		for k, v in pairs(LocalPlayer:GetAttributes()) do out[#out + 1] = "attr:" .. k .. " = " .. tostring(v) end
		local base = LocalPlayer:GetFullName() .. "."
		local n = 0
		for _, d in ipairs(LocalPlayer:GetDescendants()) do
			if d:IsA("ValueBase") then
				n = n + 1
				if n > 120 then break end
				local ok, v = pcall(function() return d.Value end)
				local full = d:GetFullName()
				out[#out + 1] = string.sub(full, #base + 1) .. " = " .. tostring(ok and v or "?")
			end
		end
		local ch = LocalPlayer.Character
		if ch then for k, v in pairs(ch:GetAttributes()) do out[#out + 1] = "char:" .. k .. " = " .. tostring(v) end end
		show(out)
	end)
	sc:Button("Escanear Workspace (nivel 1)", function()
		local out = {}
		for _, c in ipairs(workspace:GetChildren()) do
			out[#out + 1] = string.format("%s [%s] filhos=%d", c.Name, c.ClassName, #c:GetChildren())
		end
		table.sort(out)
		show(out)
	end)
	sc:Button("Mostrar fonte dos campos do perfil", function()
		local out = {}
		for field in pairs(HINTS) do
			local v = Data.get(LocalPlayer, field)
			out[#out + 1] = string.format("%s = %s  [%s]", field, fmt(v), Data.source(LocalPlayer, field))
		end
		table.sort(out)
		show(out)
	end)

	local fp = TabDev.right:Card("Campos do perfil (override)")
	fp:Label("Formatos: attr:Nome (atributo do jogador), char:Nome (atributo do personagem) ou Caminho.Valor relativo ao jogador. Vazio = heuristica por nome.")
	for _, field in ipairs({ "Clan", "Village", "Rank", "Kage", "Age", "XP", "Spins", "Eyes", "Base" }) do
		fp:Input(field, nil, Config.fieldPaths[field] or "", function(t) Config.fieldPaths[field] = t Data.reset() end, { persist = false })
	end
end

-------------------------------------------------------------------------------
-- Loops de fundo e arranque
-------------------------------------------------------------------------------
local frames = 0
Maid.add(RunService.RenderStepped:Connect(function() if Main.Visible then frames = frames + 1 end end))
task.spawn(function()
	local last = os.clock()
	while Alive do
		task.wait(0.5)
		if Main.Visible then
			local now = os.clock()
			local fps = math.floor(frames / math.max(now - last, 0.001) + 0.5)
			frames, last = 0, now
			local ms = 0
			pcall(function() ms = math.floor(Stats.Network.ServerStatsItem["Data Ping"]:GetValue() + 0.5) end)
			perfLbl.Text = string.format("%d fps  %d ms", fps, ms)
		else
			frames, last = 0, os.clock()
		end
	end
end)
task.spawn(function()
	while Alive do
		if Main.Visible and UI.active == "Home" then safe("home", refreshHome) end
		task.wait(V("misc.refresh", 1))
	end
end)

Maid.add(LocalPlayer.CharacterAdded:Connect(function(c)
	Fly.stop()
	if Flags["move.fly"] then Flags["move.fly"].Set(false, true) end
	c:WaitForChild("Humanoid", 10)
	Move.bind()
end))
Move.bind()
Clan.refreshUI()
refreshHome()
UI.status("DOOM " .. VERSION .. " carregado")
Log.add("INFO", "hub carregado")
