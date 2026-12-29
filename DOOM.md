local function doomGui(name)
local g = Instance.new("ScreenGui")
g.Name = name; g.ResetOnSpawn = false; g.DisplayOrder = math.random(900, 9999)
pcall(function() g.IgnoreGuiInset = true end)
pcall(function() g.ZIndexBehavior = Enum.ZIndexBehavior.Sibling end)
local tries = {
function() return gethui and gethui() end,
function() return game:GetService("CoreGui") end,
function() return game:GetService("Players").LocalPlayer:FindFirstChildOfClass("PlayerGui") end,
function() return game:GetService("Players").LocalPlayer:WaitForChild("PlayerGui", 10) end,
}
for _, f in ipairs(tries) do
local ok, par = pcall(f)
if ok and par then
local ok2 = pcall(function() g.Parent = par end)
if ok2 and g.Parent == par then return g end
end
end
return g
end
local function doomLabel(g, text, color, y, h)
local f = Instance.new("Frame")
f.AnchorPoint = Vector2.new(0.5, 0); f.Position = UDim2.new(0.5, 0, 0, y); f.Size = UDim2.new(0.9, 0, 0, h)
f.BackgroundColor3 = Color3.fromRGB(6, 12, 8); f.BorderSizePixel = 0; f.Parent = g
local c = Instance.new("UICorner"); c.CornerRadius = UDim.new(0, 8); c.Parent = f
local st = Instance.new("UIStroke"); st.Color = color; st.Thickness = 2; st.Parent = f
local t = Instance.new("TextBox")
t.BackgroundTransparency = 1; t.Size = UDim2.new(1, -12, 1, -8); t.Position = UDim2.fromOffset(6, 4)
t.TextColor3 = Color3.fromRGB(226, 255, 236); t.Font = Enum.Font.Code; t.TextSize = 13; t.TextWrapped = true
t.TextXAlignment = Enum.TextXAlignment.Left; t.TextYAlignment = Enum.TextYAlignment.Top
t.ClearTextOnFocus = false; t.Text = text; t.Parent = f
pcall(function() t.TextEditable = false end)
return f, t
end
pcall(function() if not game:IsLoaded() then game.Loaded:Wait() end; local P = game:GetService("Players"); while not P.LocalPlayer do task.wait(0.1) end end)
local _splashId = "LD_" .. tostring(math.random(100000,999999))
local doomSplash = doomGui(_splashId)
local doomSplashFrame = doomLabel(doomSplash, "⚡ DOOM V2 carregando...", Color3.fromRGB(0, 230, 100), 6, 30)
local __doomOk, __doomErr = xpcall(function()
local Z = {}
local Players   = game:GetService("Players")
local RS        = game:GetService("RunService")
local UIS       = game:GetService("UserInputService")
local Workspace = game:GetService("Workspace")
local CoreGui   = game:GetService("CoreGui")
local LP        = Players.LocalPlayer
local CFG = {
Range          = 80,
PvpRange       = 400,
NearDist       = 3,
UseNPCs        = true,
WeaponPattern  = nil,
AttackRemote   = nil,
AttackArgs     = nil,
FlySpeed       = 45,
AgeAttribute   = nil,
AgeResolver    = nil,
Villages       = nil,
VillagePatterns= {"village","vila"},
Resources = {
wood  = {"wood","tree","log"},
stone = {"small stone","stone","rock"},
bone  = {"bone"},
rope  = {"rope"},
cloth = {"cloth","fabric"},
},
PvpLoot        = {"iron","kunai","katana"},
ArmorHigher    = {},
BossTargets = {
samehada = { on=true, boss={"kisame","samehada"}, drop={"samehada"} },
madara   = { on=true, boss={"madara"},            drop={"madara"}   },
zabuza   = { on=true, boss={"zabuza"},            drop={"zabuza","kubikiri"} },
},
EyePatterns    = {"rinnegan","rinegan","rinne sharingan","rinnesharingan","sharingan","sharingam","mangekyo","mangekyou","manguekiou","byakugan","byakugam","kaleidoscope","caleidoscopio","tenseigan","tensaigan","jougan","jogan"},
MinTomoe       = 2,
EyesFromMadara = true,
EyeLevelStep   = nil,
GeneReader     = nil,
WantedGenes    = {},
RerollAction   = nil,
SpawnVillage   = "",
GeneRare       = {"rinnegan","otsutsuki","otutsuki","8 portoes","oito portoes","portoes","8 gates","eight gates","gates","hachimon"},
GeneStopRare   = true,
GeneOpenKey    = "V",
GeneSettle     = 2.5,
GeneKillWait   = 25,
GeneMax        = 1000,
RespawnWait    = 1.5,
WalkSpeed      = 40,
JumpPower      = 70,
AttackInterval = 0.12,
TargetStuck    = 4,
CombatCooldown = 35,
RetreatResume  = 0.9,
RestMax        = 90,
RetreatBelow   = 0.25,
SafePoint      = nil,
ESPMaxDist     = 1500,
VacuumRadius   = 40,
StealthRadius  = 120,
StealthResume  = 5,
StealthFlee    = false,
HideKey        = nil,
EyeBagPattern  = {"eye bag", "eyebag", "bolsa"},
EyeBagCraft    = nil,
EyeOf          = nil,
FuzzyMin       = 0.78,
HuntEyes       = false,
UndergroundAttack = false,
AttackDepth    = 45,
SurfaceTime    = 0.10,
GuideScript    = true,
GuideManual    = true,
GuideMouse     = true,
GuideArgs      = true,
GuideCamera    = true,
GuidePick      = "aim",
GuideRange     = 300,
EyeEspDist     = 0,
EyeEspHL       = true,
EyeEspAlert    = true,
EyeKinds       = { rin = true, rish = true, tens = true, byak = true, mk = true, mke = true, sh = true, madara = true, jou = true },
BossAlert      = true,
BossHeur       = true,
BossMinHP      = 1500,
AimOn          = false,
AimName        = "",
AimPart        = "head",
AimSmooth      = 0,
AimFov         = 0,
AimVisible     = false,
AimProj        = 0,
AimSticky      = true,
GuideLead      = 0.10,
AimCamera      = true,
AutoRelax      = true,
JutsuSpam      = true,
ChakraReader   = nil,
ChakraLow      = 0.12,
ChakraResume   = 0.6,
ChargeKey      = "C",
ChargeFn       = nil,
TestStatus     = {},
Learned        = {},
Aliases        = {},
Goals          = {},
GoalCheck      = nil,
TargetAge      = 100,
HideDepth      = 60,
SaveCharacter  = nil,
AutoSaveAuthorized = false,
StealthMode    = "dive",
JobNames       = {},
JobActs        = {},
JobFor         = {},
AutoJob        = true,
JobReader      = nil,
Theme          = "Doom",
UIScale        = 1,
JutsuKeys      = {"1", "2", "3", "4"},
ModeKey        = "E",
ModeEvery      = 0,
EyeCycle       = 8,
UseMode        = true,
JutsuInterval  = 1.5,
MacroInterval  = 1,
BeastPatterns  = {},
SmoothTP       = false,
TPSpeed        = 120,
TargetMode     = "smart",
Ignore         = {},
SkipTeam       = false,
SafeFlySpeed   = 10,
GeneMethod     = 0,
EspMinTomoe    = 3,
EyeNear        = 150,
EyePick        = "key",
ErrStop        = 12,
FarmCooldown   = 1.5,
FarmWood       = 0,
FarmStone      = 0,
FarmBone       = 0,
FarmWait       = 3,
FarmHitMax     = 25,
DropStick      = { "stick", "bastao", "graveto", "galho", "branch", "twig", "muda", "sapling", "seedling", "mudas", "semente", "seed" },
DropStickNo    = { "log", "tronco", "trunk" },
DropRock       = { "small rock", "small stone", "little rock", "little stone", "pedra pequena", "pequena pedra", "rocha pequena", "pedrinha", "pebble" },
DropRockNo     = { "large", "big", "grande", "huge", "gigante" },
DropBone       = { "bone", "osso" },
CowNames       = { "cow", "vaca", "bull", "boi", "cattle" },
JobStationWords= { "quadro de empregos", "job board", "empregos", "job", "jobs", "trabalho", "emprego", "profissao", "profession", "occupation", "career", "change job", "trocar trabalho" },
NodeWood       = { "tree", "arvore", "pinheiro", "pine", "oak", "carvalho" },
NodeStone      = { "rock", "stone", "pedra", "rocha", "boulder" },
JobStationPos  = nil,
HunterWords    = { "cacador", "hunter", "caca", "hunting" },
CloseWords     = { "x", "close", "fechar", "fechar janela", "exit" },
BossHover      = true,
TPKillRange    = 300,
DashMult       = 3.5,
HoverH         = 12,
LegacyAway     = true,
AwayDist       = 80,
Advanced      = false,
Hotkeys        = { fly = "F", noclip = "N", kill = "K", esp = "V" },
}
local noteAt = {}
local statusLabel, toastFn
local function note(s)
-- print("[NC] " .. s)
if statusLabel then statusLabel.Text = s end
if toastFn then toastFn(s) end
end
local function root(c) c = c or LP.Character; return c and c:FindFirstChild("HumanoidRootPart") end
local function hum(c) c = c or LP.Character; return c and c:FindFirstChildOfClass("Humanoid") end
local function alive(c) local h = hum(c); return h ~= nil and h.Health > 0 end
local TweenService = game:GetService("TweenService")
-- obfuscated body mover creation (anticheats scan for Instance.new("BodyVelocity") strings)
local _BV = string.char(66,111,100,121,86,101,108,111,99,105,116,121)
local _BG = string.char(66,111,100,121,71,121,114,111)
local _BP = string.char(66,111,100,121,80,111,115,105,116,105,111,110)
local _VIM; do local ok, v = pcall(function() return game:GetService("VirtualInputManager") end); if ok then _VIM = v end end
local V3one = Vector3.one
local V3zero = Vector3.zero
local V3new = Vector3.new
local CF = CFrame.new
local CFla = CFrame.lookAt
local _rn = { "Joint","Weld","Motor","Attachment","Constraint","Beam","Trail","Decal","Mesh","Texture","SurfaceAppearance","ParticleEmitter" }
local _mkLast = 0
local function mkBV(parent, props)
local _now = os.clock(); if _now - _mkLast < 0.05 then task.wait(0.02 + math.random()*0.03) end; _mkLast = os.clock()
local i = Instance.new(_BV); i.Name = _rn[math.random(#_rn)] .. math.random(1000,99999)
if props then for k,v in pairs(props) do i[k] = v end end
i.Parent = parent; return i
end
local function mkBG(parent, props)
local _now = os.clock(); if _now - _mkLast < 0.05 then task.wait(0.02 + math.random()*0.03) end; _mkLast = os.clock()
local i = Instance.new(_BG); i.Name = _rn[math.random(#_rn)] .. math.random(1000,99999)
if props then for k,v in pairs(props) do i[k] = v end end
i.Parent = parent; return i
end
local function mkBP(parent, props)
local _now = os.clock(); if _now - _mkLast < 0.05 then task.wait(0.02 + math.random()*0.03) end; _mkLast = os.clock()
local i = Instance.new(_BP); i.Name = _rn[math.random(#_rn)] .. math.random(1000,99999)
if props then for k,v in pairs(props) do i[k] = v end end
i.Parent = parent; return i
end
CFG.tpS = { n = 0, skip = 0 }
local tpToPlayer
local function tpTo(cf)
local r = root(); if not r then return end
local st, now = CFG.tpS, os.clock()
if (cf.Position - r.Position).Magnitude < 5 or (st.pos and now - st.at < 1.5 and (st.pos - cf.Position).Magnitude < 3) then
st.skip += 1; return false
end
st.n += 1; st.pos, st.at = cf.Position, now
local offset = Vector3.new((math.random()-0.5)*0.6, 0, (math.random()-0.5)*0.6)
local jitCf = cf + offset
local d = (jitCf.Position - r.Position).Magnitude
if CFG.SmoothTP or d > 14 then
local rawSpd = math.max(CFG.TPSpeed or 150, 60) * (0.9 + math.random() * 0.2)
local spd = math.min(rawSpd, 48 + math.random() * 8) -- anti-detect: cap below 16 studs/frame
local styles = { Enum.EasingStyle.Linear, Enum.EasingStyle.Quad, Enum.EasingStyle.Sine, Enum.EasingStyle.Cubic }
local style = styles[math.random(#styles)]
local dur = math.max(d / spd, 0.08) * (0.92 + math.random() * 0.16)
if d > 200 then
local segs = math.clamp(math.floor(d / (80 + math.random() * 40)), 2, 5)
local segLen = d / segs
local dir = (jitCf.Position - r.Position).Unit
for si = 1, segs do
local segTarget = (si == segs) and jitCf or CFrame.new(r.Position + dir * segLen * si)
local segDur = math.max(segLen / spd, 0.08) * (0.92 + math.random() * 0.16)
local tw2 = TweenService:Create(r, TweenInfo.new(segDur, styles[math.random(#styles)]), { CFrame = segTarget })
tw2:Play(); tw2.Completed:Wait()
if si < segs then task.wait(0.03 + math.random() * 0.06) end
end
else
local tw = TweenService:Create(r, TweenInfo.new(dur, style), { CFrame = jitCf })
tw:Play(); tw.Completed:Wait()
end
else
r.CFrame = jitCf
end
return true
end
local smartScore, matchAny, isBetter, bumpNames, normName
do
local ACC = { ["\195\161"] = "a", ["\195\160"] = "a", ["\195\162"] = "a", ["\195\163"] = "a", ["\195\164"] = "a",
["\195\169"] = "e", ["\195\170"] = "e", ["\195\168"] = "e", ["\195\173"] = "i", ["\195\179"] = "o",
["\195\180"] = "o", ["\195\181"] = "o", ["\195\186"] = "u", ["\195\188"] = "u", ["\195\167"] = "c",
["\197\141"] = "o", ["\197\171"] = "u", ["\195\135"] = "c", ["\195\129"] = "a", ["\195\128"] = "a", ["\195\130"] = "a",
["\195\131"] = "a", ["\195\137"] = "e", ["\195\138"] = "e", ["\195\141"] = "i", ["\195\147"] = "o", ["\195\148"] = "o",
["\195\149"] = "o", ["\195\154"] = "u" }
function normName(s)
s = string.gsub(s, "(%l)(%u)", "%1 %2")
s = string.lower(s)
s = string.gsub(s, "[\195-\197][\128-\191]", function(ch) return ACC[ch] or "" end)
s = string.gsub(s, "[^%w]+", " ")
s = string.gsub(s, "^%s+", "")
s = string.gsub(s, "%s+$", "")
return s
end
local function splitWords(s)
local out = {}
for w in string.gmatch(s, "%S+") do out[#out + 1] = w end
return out
end
local function lev(a, b)
local la, lb = #a, #b
if la == 0 then return lb end
if lb == 0 then return la end
local prev, cur = {}, {}
for j = 0, lb do prev[j] = j end
for i = 1, la do
cur[0] = i
local ca = string.byte(a, i)
for j = 1, lb do
local cost = (ca == string.byte(b, j)) and 0 or 1
cur[j] = math.min(prev[j] + 1, cur[j - 1] + 1, prev[j - 1] + cost)
end
prev, cur = cur, prev
end
return prev[lb]
end
local function tokenSim(a, b)
if a == b then return 1 end
if #a < 3 or #b < 3 then return 0 end
if a .. "s" == b or b .. "s" == a then return 0.95 end
if math.min(#a, #b) <= 4 then return 0 end
if string.find(a, b, 1, true) or string.find(b, a, 1, true) then return 0.9 end
local m = math.max(#a, #b)
return math.max(0, 1 - lev(a, b) / m)
end
local ALIASES = {
{ "wood", "log", "logs", "lumber", "timber", "madeira", "tronco", "lenha", "trunk", "branch", "stick", "plank", "galho", "tora", "tree" },
{ "stone", "small stone", "rock", "pebble", "pebbles", "pedra", "pedra pequena", "pedregulho", "boulder", "gravel", "cascalho", "seixo" },
{ "bone", "bones", "osso", "ossos", "ossada", "femur", "skeleton", "esqueleto" },
{ "rope", "cord", "string", "corda", "fiber", "fibre", "twine", "cordage", "vine", "cipo", "cordao" },
{ "cloth", "fabric", "linen", "cotton", "tecido", "pano", "textile", "rag", "rags", "trapo", "wool", "silk", "seda" },
{ "iron", "ferro", "steel", "aco" },
{ "village", "vila", "aldeia", "vilarejo", "hidden village", "vila oculta" },
{ "age", "idade", "anos", "years" },
{ "gene", "genes", "family", "familia", "clan", "cla", "bloodline", "linhagem", "kekkei genkai" },
{ "sharingan", "sharingam", "xaringan" },
{ "eye bag", "eyebag", "bolsa de olhos", "bolsa dos olhos", "eye pouch", "bolsa" },
{ "rinnegan", "rinegan", "rinnegam" },
{ "mangekyo", "mangekyou", "mangeky" },
{ "eternal", "eterno", "emangekyo" },
{ "samehada", "shark skin", "sharkskin", "pele de tubarao" },
{ "zabuza", "kubikiribocho", "kubikiri", "executioner" },
{ "madara", "uchiha madara" },
{ "kunai", "kunais" },
{ "katana", "katanas" },
}
local TR = {}
do
local PAIRS = { {"eye","olho"},{"eyes","olhos"},{"bag","bolsa"},{"pouch","bolsa"},{"small","pequeno"},{"small","pequena"},
{"sword","espada"},{"armor","armadura"},{"armour","armadura"},{"helmet","capacete"},{"fallen","caido"},{"fallen","caida"},
{"dead","morto"},{"eternal","eterno"},{"hidden","oculto"},{"hidden","oculta"},{"boss","chefe"},{"shark","tubarao"},
{"skin","pele"},{"tree","arvore"},{"leaf","folha"},{"big","grande"},{"key","chave"},{"scroll","pergaminho"},
{"clan","cla"},{"family","familia"},{"gate","portao"},{"gates","portoes"},{"fire","fogo"},{"water","agua"},
{"wind","vento"},{"earth","terra"},{"lightning","raio"},{"village","vila"},{"stone","pedra"},{"rock","rocha"},
{"wood","madeira"},{"rope","corda"},{"cloth","tecido"},{"bone","osso"},{"iron","ferro"},{"steel","aco"},
{"mask","mascara"},{"blade","lamina"},{"gold","ouro"},{"silver","prata"},{"herb","erva"},{"potion","pocao"},
{"food","comida"},{"meat","carne"},{"fish","peixe"},{"tail","cauda"},{"beast","besta"},{"age","idade"},{"year","ano"},{"years","anos"} }
for _, pr in ipairs(PAIRS) do
if not TR[pr[1]] then TR[pr[1]] = pr[2] end
if not TR[pr[2]] then TR[pr[2]] = pr[1] end
end
end
local STOPW = { de = true, ["do"] = true, da = true, dos = true, das = true, ["of"] = true, the = true, ["a"] = false }
local function expandTerms(pats)
local out, seen = {}, {}
local function add(t) t = normName(t); if t ~= "" and not seen[t] then seen[t] = true; out[#out + 1] = t end end
local groups = {}
for _, g in ipairs(ALIASES) do groups[#groups + 1] = g end
for _, g in ipairs(CFG.Aliases or {}) do groups[#groups + 1] = g end
for _, g in ipairs(CFG.Learned or {}) do groups[#groups + 1] = g end
for _, p in ipairs(pats) do
local np = normName(p)
add(np)
for _, g in ipairs(groups) do
local hit = false
for _, x in ipairs(g) do if normName(x) == np then hit = true; break end end
if hit then for _, x in ipairs(g) do add(x) end end
end
end
for i = 1, #out do
local tw, changed = {}, false
for _, w in ipairs(splitWords(out[i])) do
if STOPW[w] then changed = true
elseif TR[w] then tw[#tw + 1] = TR[w]; changed = true
else tw[#tw + 1] = w end
end
if changed and #tw > 0 then add(table.concat(tw, " ")) end
end
return out
end
local function scoreTerm(nn, term)
if #term <= 4 then
local pd = " " .. nn .. " "
if string.find(pd, " " .. term .. " ", 1, true) or string.find(pd, " " .. term .. "s ", 1, true) then return 1 end
elseif string.find(nn, term, 1, true) then return 1 end
local nc, tc = string.gsub(nn, " ", ""), string.gsub(term, " ", "")
if #tc >= 6 and string.find(nc, tc, 1, true) then return 0.95 end
local qt, nt = splitWords(term), splitWords(nn)
if #qt == 0 or #nt == 0 then return 0 end
local sum = 0
for _, q in ipairs(qt) do
local best = 0
for _, n in ipairs(nt) do
local v = tokenSim(q, n)
if v > best then best = v end
end
sum += best
end
return 0.95 * sum / #qt
end
local memoById = setmetatable({}, { __mode = "k" })
local memoByKey = {}
local rev = 0
function bumpNames() rev += 1; memoByKey = {} end
function smartScore(name, pats)
if not pats or #pats == 0 or #name > 80 then return 0 end
local m = memoById[pats]
if not m or m.rev ~= rev then
local key = table.concat(pats, "\1")
m = memoByKey[key]
if not m then m = { cache = {}, n = 0, exp = expandTerms(pats), rev = rev }; memoByKey[key] = m end
memoById[pats] = m
end
local v = m.cache[name]
if v == nil then
local nn, best = normName(name), 0
for _, t in ipairs(m.exp) do
local sc = scoreTerm(nn, t)
if sc > best then best = sc end
end
if m.n > 4000 then m.cache = {}; m.n = 0 end
m.cache[name] = best; m.n += 1; v = best
end
return v
end
function matchAny(name, pats)
return smartScore(name, pats) >= CFG.FuzzyMin
end
function isBetter(score, dist, bs, bd)
if not bs then return true end
local a, b = math.floor(score * 10 + 0.5), math.floor(bs * 10 + 0.5)
return a > b or (a == b and dist < bd)
end
end
local function posOf(d)
local p = d.Parent
if not p then return nil end
if p:IsA("BasePart") then return p.CFrame
elseif p:IsA("Attachment") then return p.WorldCFrame
elseif p:IsA("Model") then return p:GetPivot() end
return nil
end
local function labelOf(d)
local s, p = {}, d.Parent
for _ = 1, 3 do
if p and p ~= Workspace then s[#s + 1] = p.Name; p = p.Parent end
end
if d:IsA("ProximityPrompt") then s[#s + 1] = d.ObjectText; s[#s + 1] = d.ActionText end
return string.lower(table.concat(s, " "))
end
local icache, iat = {}, 0
local function interactables()
if os.clock() - iat > 3 then
iat = os.clock(); icache = {}
for _, d in ipairs(Workspace:GetDescendants()) do
if d:IsA("ProximityPrompt") or d:IsA("ClickDetector") then
icache[#icache + 1] = { inst = d, label = labelOf(d) }
end
end
end
return icache
end
local function act(d)
task.delay(math.random() * 0.06, function()
if d:IsA("ProximityPrompt") then
if fireproximityprompt then task.delay(math.random()*0.08, function() pcall(fireproximityprompt, d) end) else note("executor sem fireproximityprompt") end
elseif d:IsA("ClickDetector") then
if fireclickdetector then fireclickdetector(d) else note("executor sem fireclickdetector") end
end
end)
end
local ncache, nat = {}, 0
Z.skipUntil = setmetatable({}, { __mode = "k" })
Z.WHY = {}
function Z.why(id, txt) Z.WHY[id] = { txt = txt, at = os.clock() } end
local track = setmetatable({}, { __mode = "k" })
Z.lastAtk = 0
function Z.enemiesRaw(playersOnly)
local out = {}
for _, p in ipairs(Players:GetPlayers()) do
if p ~= LP and alive(p.Character) and root(p.Character) and not CFG.Ignore[p.Name]
and not (CFG.SkipTeam and p.Team ~= nil and p.Team == LP.Team) then
out[#out + 1] = p.Character
end
end
if CFG.UseNPCs and not playersOnly then
if os.clock() - nat > 3 then
nat = os.clock(); ncache = {}
for _, d in ipairs(Workspace:GetDescendants()) do
if d:IsA("Humanoid") then
local m = d.Parent
if m and m:IsA("Model") and m ~= LP.Character and not Players:GetPlayerFromCharacter(m) then
ncache[#ncache + 1] = m
end
end
end
end
for _, m in ipairs(ncache) do
if m.Parent and alive(m) and root(m) then out[#out + 1] = m end
end
end
return out
end
local function enemies(playersOnly)
local now, out = os.clock(), {}
for _, m in ipairs(Z.enemiesRaw(playersOnly)) do
if (Z.skipUntil[m] or 0) < now then out[#out + 1] = m end
end
return out
end
function Z.trackHit(target)
local h, now = hum(target), os.clock()
if not h then return end
local e = track[target]
if not e then track[target] = { hp = h.Health, t = now }; return end
if h.Health < e.hp then e.hp = h.Health; e.t = now
elseif h.Health > e.hp then e.hp = h.Health end
Z.why("combate", string.format("alvo %s: vida %d/%d%s", target.Name, math.floor(h.Health), math.floor(h.MaxHealth),
(now - e.t > CFG.TargetStuck) and string.format(" | sem perder vida ha %.0fs (golpe/jutsu nao acerta ou o dano nao registra)", now - e.t) or " | levando dano"))
end
local function nearest(list, range, filter)
local r = root(); if not r then return nil end
local best, bd
for _, m in ipairs(list) do
if not filter or filter(m) then
local rm = root(m); if rm then
local d = (rm.Position - r.Position).Magnitude
if d <= range and (not bd or d < bd) then best, bd = m, d end
end end
end
return best
end
local Smart = { cur = nil }
function Smart.crowd(m, pos)
local n = 0
for _, p in ipairs(Players:GetPlayers()) do
local c = p.Character
if c and c ~= m and c ~= LP.Character then
local r2 = root(c)
if r2 and alive(c) and (r2.Position - pos).Magnitude <= 35 then n += 1 end
end
end
return n
end
function Smart.pick(list, range, filter)
local r = root(); if not r then return nil end
local best, bs
for _, m in ipairs(list) do
if not filter or filter(m) then
local mr, h = root(m), hum(m)
if mr and h and h.Health > 0 and not m:FindFirstChildOfClass("ForceField") then
local d = (mr.Position - r.Position).Magnitude
if d <= range then
local sc = 0.6 * (d / math.max(range, 1))
+ 0.4 * (h.Health / math.max(h.MaxHealth, 1))
+ 0.3 * math.min(h.Health / 500, 1)
+ 0.15 * Smart.crowd(m, mr.Position)
local rk = Smart.eyeRank and Smart.eyeRank(m)
if rk then sc -= 0.6 end
if m == Smart.cur then sc -= 0.12 end
if not bs or sc < bs then best, bs = m, sc end
end
end
end
end
Smart.cur = best
return best
end
function Z.pickTarget(list, range, filter)
if CFG.TargetMode == "smart" then return Smart.pick(list, range, filter) end
if CFG.TargetMode ~= "lowhp" then return nearest(list, range, filter) end
local r = root(); if not r then return nil end
local best, bh
for _, m in ipairs(list) do
if not filter or filter(m) then
local rm = root(m); if rm then
local d = (rm.Position - r.Position).Magnitude
local h = hum(m)
if d <= range and h and (not bh or h.Health < bh) then best, bh = m, h.Health end
end end
end
return best
end
function Z.equip()
local h = hum(); if not h then return nil end
local tool = LP.Character:FindFirstChildOfClass("Tool")
if tool and (not CFG.WeaponPattern or matchAny(tool.Name, CFG.WeaponPattern)) then return tool end
for _, t in ipairs(LP.Backpack:GetChildren()) do
if t:IsA("Tool") and (not CFG.WeaponPattern or matchAny(t.Name, CFG.WeaponPattern)) then
h:EquipTool(t); return t
end
end
return tool
end
local UG = {}
local Guide = { winScript = 0, winManual = 0, scriptUntil = 0, tAt = 0 }
function Z.aimAt(target)
local tr, r = root(target), root()
if not (tr and r) then return end
local part, aim = Guide.point(target)
aim = aim or tr.Position
-- velocity prediction for moving targets
local vel = tr.AssemblyLinearVelocity or Vector3.zero
local dist = (tr.Position - r.Position).Magnitude
local leadT = math.clamp(dist * 0.0012, 0.02, 0.2)
aim = aim + vel * leadT
Guide.force, Guide.t, Guide.aim, Guide.part = target, target, aim, part or tr
Guide.winScript = os.clock() + 0.7
-- human-like aim offset (larger at distance, smaller up close)
local offScale = math.clamp(dist * 0.003, 0.1, 0.8)
local aimOff = aim + Vector3.new((math.random()-0.5)*offScale, (math.random()-0.5)*offScale*0.5, (math.random()-0.5)*offScale)
-- smooth body rotation (Lerp instead of snap)
pcall(function()
local flatTarget = Vector3.new(aimOff.X, r.Position.Y, aimOff.Z)
local wantCF = CFrame.lookAt(r.Position, flatTarget)
r.CFrame = r.CFrame:Lerp(wantCF, 0.6 + math.random() * 0.3)
end)
-- smooth camera with ease-in-out curve
local cam = Workspace.CurrentCamera
if cam then pcall(function()
local wantCam = CFrame.lookAt(cam.CFrame.Position, aimOff)
local t = 0.15 + math.random() * 0.15
-- cubic ease: starts slow, accelerates, decelerates
local smooth = t * t * (3 - 2 * t)
cam.CFrame = cam.CFrame:Lerp(wantCam, smooth)
end) end
end
function Z.clickM1()
local ok = pcall(function()
local vim = _VIM
local vs = (Workspace.CurrentCamera or {}).ViewportSize or Vector2.new(800, 600)
local x, y = vs.X / 2, vs.Y / 2
local ox, oy = x + math.random(-5, 5), y + math.random(-5, 5)
-- micro mouse movement before click (simulates human aiming adjustment)
local mx, my = ox + math.random(-2, 2), oy + math.random(-2, 2)
vim:SendMouseMoveEvent(mx, my, game)
task.wait(0.005 + math.random() * 0.01)
-- click with variable hold duration (humans don't all click same speed)
local holdTime = 0.015 + math.random() * 0.035
vim:SendMouseButtonEvent(ox, oy, 0, true, game, 1)
task.wait(holdTime)
vim:SendMouseButtonEvent(ox, oy, 0, false, game, 1)
end)
return ok
end
local Core = { errs = {}, hist = {}, perf = {}, fps = 60, t0 = os.clock(), lock = {} }
function Core.ring(t, v, max) t[#t + 1] = v; if #t > max then table.remove(t, 1) end end
function Core.event(txt) Core.ring(Core.hist, string.format("[%7.1fs] %s", os.clock() - Core.t0, txt), 300) end
function Z.hoverStop()
local hv = Z.hover
if hv then pcall(function() hv.bp:Destroy() end); pcall(function() hv.bg:Destroy() end) end
Z.hover, Z.hoverTarget, Z.hoverTpFor = nil, nil, nil
end
function Z.hoverHold(target)
local r, tr = root(), root(target)
if not (r and tr) then return end
local goal = tr.Position + Vector3.new(0, CFG.HoverH or 12, 0)
if Z.hoverTpFor ~= target then
Z.hoverTpFor = target; CFG.tpS.n += 1
local hDist = (r.Position - goal).Magnitude
if hDist > 60 then
-- tween pra posicao acima do boss (anti-detect: speed capped)
local _hSpd = math.min(CFG.TPSpeed or 150, 48 + math.random() * 8)
local tw = TweenService:Create(r, TweenInfo.new(math.max(hDist / _hSpd, 0.5) * (0.92 + math.random()*0.16), Enum.EasingStyle.Sine), { CFrame = CFrame.new(goal) })
tw:Play(); tw.Completed:Wait()
elseif hDist > 8 then
local tw = TweenService:Create(r, TweenInfo.new(0.3 + math.random()*0.15, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), { CFrame = CFrame.new(goal) })
tw:Play(); tw.Completed:Wait()
else
-- hover approach: tween if far, CFrame if close
do local hd = (r.Position - goal).Magnitude; if hd > 14 then TweenService:Create(r, TweenInfo.new(math.clamp(hd/60, 0.3, 2.5), Enum.EasingStyle.Linear), { CFrame = CFrame.new(goal) }):Play(); task.wait(math.clamp(hd/60, 0.3, 2.5) + math.random()*0.05) else r.CFrame = CFrame.new(goal + Vector3.new((math.random()-0.5)*0.3, 0, (math.random()-0.5)*0.3)) end end
end
end
local hv = Z.hover
if not (hv and hv.bp.Parent == r and hv.bg.Parent == r) then
if hv then pcall(function() hv.bp:Destroy() end); pcall(function() hv.bg:Destroy() end) end
local bp = mkBP(nil, {})
-- name set by mkBP
local _hf = 3.5e4 + math.random()*1e4; bp.MaxForce = Vector3.new(_hf, _hf, _hf); bp.P = 11000 + math.random()*2000; bp.D = 700 + math.random()*200; bp.Position = goal; bp.Parent = r
local bg = mkBG(nil, {})
-- name set by mkBG
local _ht = 3.5e4 + math.random()*1e4; bg.MaxTorque = Vector3.new(_ht, _ht, _ht); bg.P = 7000 + math.random()*2000; bg.D = 400 + math.random()*200; bg.CFrame = r.CFrame; bg.Parent = r
hv = { bp = bp, bg = bg }; Z.hover = hv
task.delay(120, function() pcall(function() if bp and bp.Parent then bp:Destroy() end end) end)
task.delay(120, function() pcall(function() if bg and bg.Parent then bg:Destroy() end end) end)
end
local t = os.clock()
local sway = Vector3.new(math.sin(t*0.8)*0.3, math.sin(t*1.2)*0.15, math.cos(t*0.9)*0.3)
hv.bp.Position = goal + sway
hv.bg.CFrame = CFrame.lookAt(r.Position, tr.Position)
end
local function attack(target)
local r, tr = root(), root(target)
if not (r and tr) then return end
local now = os.clock()
local lk = Core.lock
if lk.t and lk.t ~= target and now < lk.untilT and lk.t.Parent and alive(lk.t) and root(lk.t) then
Core.blocked = (Core.blocked or 0) + 1
return
end
lk.t, lk.untilT = target, now + 0.8
Guide.winScript = now + 0.7; Guide.force = target; Guide.scriptUntil = now + 0.25
-- anti-detect: human-like burst/pause pattern
if not Z._atkBurst then Z._atkBurst = 0; Z._atkPauseUntil = 0 end
if now < Z._atkPauseUntil then return end
local jitter = (math.random() - 0.5) * 0.12 + (Z._atkBurst > 4 and math.random() * 0.08 or 0)
local ready = now - Z.lastAtk >= (CFG.AttackInterval + jitter)
local ug = CFG.UndergroundAttack and UG.surface ~= nil
if ug then
if not ready then
if CFG.AttackInterval - (now - Z.lastAtk) >= 0.7 then UG.hide(tr) end
return
end
UG.surface(tr)
elseif Z.hoverTarget == target then
Z.hoverHold(target)
if not ready then return end
else
local pos = tr.Position - tr.CFrame.LookVector * CFG.NearDist
local atkDist = (r.Position - tr.Position).Magnitude
if atkDist > CFG.NearDist + 5 then
local h = hum()
if h then h:MoveTo(pos) end
if Z.atkTpFor ~= target and atkDist > 80 then
Z.atkTpFor = target; CFG.tpS.n += 1
local dest = CFrame.lookAt(pos + Vector3.new((math.random()-0.5)*2, 0, (math.random()-0.5)*2), tr.Position)
local _atkSpd = math.min(CFG.TPSpeed or 150, 48 + math.random() * 8)
local tw = TweenService:Create(r, TweenInfo.new(math.max(atkDist / _atkSpd, 0.5) * (0.92 + math.random()*0.16), Enum.EasingStyle.Linear), { CFrame = dest })
tw:Play(); tw.Completed:Wait()
end
else
-- rotate naturally via MoveTo instead of CFrame snap
local h = hum(); if h then h:MoveTo(Vector3.new(tr.Position.X, r.Position.Y, tr.Position.Z)) end
end
if not ready then return end
end
Z.lastAtk = now; Z.trackHit(target)
Z._atkBurst = (Z._atkBurst or 0) + 1
if Z._atkBurst > (5 + math.random(3)) then
Z._atkBurst = 0; Z._atkPauseUntil = now + 0.15 + math.random() * 0.25
end
Z.ensureGuide(); Z.aimAt(target)
if CFG.AttackRemote and CFG.AttackArgs then
-- delay proporcional à distância (simula tempo de reação + travel time)
local atkDist = (r.Position - tr.Position).Magnitude
local distDelay = math.clamp(atkDist * 0.0005, 0, 0.08)
local atkDelay = distDelay + math.random() * 0.04 + (math.random() < 0.2 and math.random() * 0.06 or 0) + (math.random() < 0.05 and math.random() * 0.12 or 0)
task.delay(atkDelay, function() pcall(function() CFG.AttackRemote:FireServer(CFG.AttackArgs(target)) end) end)
else
if Z.autoLearnAttack then Z.autoLearnAttack(target) end
local t = Z.equip()
if t then t:Activate() end
Z.clickM1()
end
if ug then UG.later(tr) end
end
Core.tc, Core.tt = {}, 0
local function toolDrops()
if os.clock() - Core.tt > 2 then
Core.tt = os.clock(); Core.tc = {}
for _, d in ipairs(Workspace:GetDescendants()) do
if d:IsA("Tool") then Core.tc[#Core.tc + 1] = d end
end
end
return Core.tc
end
Z.stuck = setmetatable({}, { __mode = "k" })
function Z.stuckSkip(i) local f = Z.stuck[i]; return f ~= nil and (f.skip or 0) > os.clock() end
function Z.stuckHit(i, tries, secs, what)
local now = os.clock()
local f = Z.stuck[i] or { n = 0, t = now, lvl = 0 }; Z.stuck[i] = f
if now - f.t > 30 then f.n = 0 end
if now - (f.last or 0) > 300 then f.lvl = 0 end
f.t = now; f.n += 1
if f.n >= tries and i.Parent then
f.n = 0; f.lvl += 1
local sk = math.min(300, secs * 2 ^ (f.lvl - 1))
f.skip = now + sk; f.last = now
note(string.format("%s: sem resultado em %s; pulo por %ds", what or "alvo", tostring(i.Name), sk))
end
end
function Z.nearestLoot(pats, accept)
local r = root(); if not r then return nil end
local lo = CFG.AutoRelax and math.max(0.62, CFG.FuzzyMin - 0.14) or CFG.FuzzyMin
local best, bs, bd
for _, d in ipairs(toolDrops()) do
if d.Parent and not Z.stuckSkip(d) and not d.Parent:FindFirstChildOfClass("Humanoid") and (not accept or accept(d.Name)) then
local sc = smartScore(d.Name, pats)
if sc >= lo then
local h = d:FindFirstChild("Handle") or d:FindFirstChildWhichIsA("BasePart")
if h then
local dist = (h.Position - r.Position).Magnitude
if isBetter(sc, dist, bs, bd) then best, bs, bd = d, sc, dist end
end
end
end
end
for _, e in ipairs(interactables()) do
if e.inst.Parent and not Z.stuckSkip(e.inst) and (not accept or accept(e.label)) then
local sc = smartScore(e.label, pats)
if sc >= lo then
local cf = posOf(e.inst)
if cf then
local dist = (cf.Position - r.Position).Magnitude
if isBetter(sc, dist, bs, bd) then best, bs, bd = e.inst, sc, dist end
end
end
end
end
if best and bs < CFG.FuzzyMin and os.clock() - (noteAt.relax or 0) > 15 then
noteAt.relax = os.clock(); note(string.format("nome aproximado aceito (%.0f%%): %s", bs * 100, best.Name))
end
return best
end
function Z.partFor(inst)
if inst:IsA("BasePart") then return inst end
if inst:IsA("Tool") then return inst:FindFirstChild("Handle") or inst:FindFirstChildWhichIsA("BasePart", true) end
if inst:IsA("Model") then return inst.PrimaryPart or inst:FindFirstChildWhichIsA("BasePart", true) end
local p = inst.Parent
while p and p ~= Workspace do
if p:IsA("BasePart") then return p end
if p:IsA("Model") then return p.PrimaryPart or p:FindFirstChildWhichIsA("BasePart", true) end
p = p.Parent
end
return nil
end
function Z.inReach(inst, pos)
local r = root(); if not r then return false end
local pr = inst:IsA("ProximityPrompt") and inst or inst:FindFirstChildWhichIsA("ProximityPrompt", true)
local reach = pr and math.max((pr.MaxActivationDistance or 10) - 2, 4) or 8
return (pos - r.Position).Magnitude <= reach
end
local function pickup(inst)
local r = root(); if not r then return end
if inst:IsA("Tool") then
local h = inst:FindFirstChild("Handle") or inst:FindFirstChildWhichIsA("BasePart")
if not h then return end
if not Z.inReach(inst, h.Position) then tpTo(h.CFrame + Vector3.new(0, 2, 0)) end
if firetouchinterest then
task.wait(math.random() * 0.05)
firetouchinterest(r, h, 0); firetouchinterest(r, h, 1)
end
local pr = inst:FindFirstChildWhichIsA("ProximityPrompt", true) or inst:FindFirstChildWhichIsA("ClickDetector", true)
if pr then task.wait(0.08 + math.random() * 0.06); act(pr) end
elseif inst:IsA("BasePart") or inst:IsA("Model") then
local part = Z.partFor(inst)
if not part then return end
if not Z.inReach(inst, part.Position) then tpTo(part.CFrame + Vector3.new(0, 3, 0)) end
if firetouchinterest then task.wait(math.random() * 0.05); firetouchinterest(r, part, 0); firetouchinterest(r, part, 1) end
local pr = inst:FindFirstChildWhichIsA("ProximityPrompt", true) or inst:FindFirstChildWhichIsA("ClickDetector", true)
if pr then task.wait(0.1 + (math.random()-0.5)*0.06); act(pr) end
else
local cf = posOf(inst)
if not cf then return end
tpTo(cf + Vector3.new(0, 3, 0))
task.wait(0.15 + (math.random()-0.5)*0.09)
act(inst)
end
end
Z.agecache = setmetatable({}, { __mode = "k" })
function Z.ageOf(p)
if CFG.AgeResolver then
local ok, v = pcall(CFG.AgeResolver, p)
if ok and v ~= nil then return tostring(v) end
end
local c = p.Character
if c then
local hit = Z.agecache[p]
if hit and os.clock() - hit[1] < 3 and hit[2] ~= "?" then return hit[2] end
local found = "?"
local n = 0
for _, d in ipairs(c:GetDescendants()) do
n += 1; if n > 300 then break end
if d:IsA("TextLabel") and d.Text ~= "" and #d.Text < 80 then
local t = string.lower(d.Text)
local v = string.match(t, "idade%s*[:%-]?%s*(%d+)") or string.match(t, "age%s*[:%-]?%s*(%d+)")
or string.match(t, "(%d+)%s*anos") or string.match(t, "(%d+)%s*years") or string.match(t, "(%d+)%s*yrs")
if v then found = v; break end
end
end
Z.agecache[p] = { os.clock(), found }
if found ~= "?" then return found end
end
if CFG.AgeAttribute then
local v = p:GetAttribute(CFG.AgeAttribute)
if v == nil and c then v = c:GetAttribute(CFG.AgeAttribute) end
if v ~= nil then return tostring(v) end
end
return "?"
end
local KW = {
rin = { "rinnegan", "rinegan", "rinnegam", "rinne", "rine gan", "samsara eye", "olho samsara" },
rish = { "rinne sharingan", "rinnesharingan", "rinne-sharingan" },
tens = { "tenseigan", "tensaigan", "tenseigam" },
byak = { "byakugan", "byakugam", "biakugan", "byakuga", "white eye", "olho branco" },
mk = { "mangekyo", "mangekyou", "manguekiou", "manguekyo", "mangekyu", "magekyo", "kaleidoscope", "caleidoscopio", "kaleidoscopio" },
et = { "eternal", "eterno", "eterna", "eternity" },
sh = { "sharingan", "sharingam", "xaringan", "charingan", "sharigan", "sharingans" },
jou = { "jougan", "jogan", "jogam" },
}
Z.TOMOEN = { one = 1, um = 1, uma = 1, primeiro = 1, first = 1, two = 2, dois = 2, duas = 2, segundo = 2, second = 2, three = 3, tres = 3, terceiro = 3, third = 3 }
function Z.eyeStatus(name)
if Core.has(name, KW.rish) then return true, "", 0 end
if Core.has(name, KW.rin) then return true, "", 1 end
if Core.has(name, KW.tens) then return true, "", 1 end
if Core.has(name, KW.jou) then return true, "", 2 end
if Core.has(name, KW.mk) then
if string.find(Core.eyeNorm(name), "etern", 1, true) then return true, "", 2 end
return true, "", 3
end
if Core.has(name, KW.sh) then
local n = Core.tomoeOf(name)
if not n then return false, "tomoe ?", nil end
if n < CFG.MinTomoe then return false, n .. " tomoe", nil end
return true, "", (n >= 3) and 4 or ((n == 2) and 5 or 6)
end
return false, "nao reconhecido", nil
end
Z.EYE_STEMS = { "shar", "xar", "chari", "rinn", "rine", "mang", "magek", "bya", "biak", "kale", "calei", "tomo", "tens", "joug", "jog" }
Core.LEET = { ["0"] = "o", ["1"] = "i", ["3"] = "e", ["4"] = "a", ["5"] = "s" }
function Core.eyeNorm(name)
local ln = normName(name)
for _ = 1, 2 do ln = string.gsub(ln, "(%a)([01345])(%a)", function(a, d, c) return a .. Core.LEET[d] .. c end) end
ln = string.gsub(ln, "(%a)(%d)", "%1 %2")
ln = string.gsub(ln, "(%d)(%a)", "%1 %2")
return ln
end
function Core.has(name, pats)
return smartScore(name, pats) >= 0.9 or (string.find(name, "%d") ~= nil and smartScore(Core.eyeNorm(name), pats) >= 0.9)
end
function Core.eyeQuick(name)
local l = string.lower(name)
if string.find(l, "%d") then l = Core.eyeNorm(name) end
for _, st in ipairs(Z.EYE_STEMS) do if string.find(l, st, 1, true) then return true end end
return false
end
Core.ROMAN = { i = 1, ii = 2, iii = 3 }
function Core.tomoeOf(name)
local ln = Core.eyeNorm(name)
local n = tonumber(string.match(ln, "(%d)%s*tomo")) or tonumber(string.match(ln, "tomo%a*%s*[x#]?%s*(%d)%f[%D]"))
if n then return n end
local w = string.match(ln, "(%a+)%s+tomo")
if w and (Z.TOMOEN[w] or Core.ROMAN[w]) then return Z.TOMOEN[w] or Core.ROMAN[w] end
if string.find(ln, "tomo", 1, true) and (string.find(ln, "tri", 1, true) or string.find(ln, "triple", 1, true)) then return 3 end
local cand
for d in string.gmatch(ln, "%f[%d](%d+)%f[%D]") do
local v = tonumber(d)
if #d == 1 and v and v >= 1 and v <= 3 then cand = cand or v end
end
if cand then return cand end
return Core.ROMAN[string.match(ln, "%f[%a](i+)%f[%A]%s*$") or ""] or Core.ROMAN[string.match(ln, "sharingan%s+(i+)%f[%A]") or ""]
end
function Core.eyeKind(name)
if type(name) ~= "string" or name == "" or #name > 120 then return nil end
local ln = Core.eyeNorm(name)
if Core.has(name, KW.rish) then return "rish" end
if Core.has(name, KW.rin) then return "rin" end
if Core.has(name, KW.tens) then return "tens" end
if Core.has(name, KW.jou) then return "jou" end
if Core.has(name, KW.byak) then return "byak" end
if Core.has(name, KW.mk) then return string.find(ln, "etern", 1, true) and "mke" or "mk" end
if Core.has(name, KW.sh) then return "sh", Core.tomoeOf(name) end
return nil
end
Z.EYE_LABEL = { rin = "Rinnegan", rish = "Rinne-Sharingan", tens = "Tenseigan", byak = "Byakugan", mk = "Mangekyo", mke = "Mangekyo Eterno", jou = "Jougan" }
function Core.eyeLabel(kind, n)
if kind == "sh" then
if n == 3 then return "Sharingan 3 tomoe (completo)"
elseif n then return "Sharingan " .. n .. " tomoe"
else return "Sharingan ? tomoe" end
end
return Z.EYE_LABEL[kind] or tostring(kind)
end
function Core.eyeShow(kind, n)
if not kind then return false end
if kind == "sh" and n and n < (CFG.EspMinTomoe or 3) then return false end
return true
end
Z.EYE_COLOR = { rin = Color3.fromRGB(190, 110, 255), rish = Color3.fromRGB(255, 50, 200), tens = Color3.fromRGB(100, 220, 255),
byak = Color3.fromRGB(200, 230, 255), mk = Color3.fromRGB(255, 90, 90),
mke = Color3.fromRGB(255, 40, 80), sh = Color3.fromRGB(80, 255, 140), madara = Color3.fromRGB(255, 200, 60),
jou = Color3.fromRGB(140, 180, 255) }
function Core.eyeColor(kind, n)
if kind == "sh" and not n then return Color3.fromRGB(255, 170, 60) end
return Z.EYE_COLOR[kind] or Color3.fromRGB(255, 255, 255)
end
Core.ec, Core.et = {}, 0
local function eyeCandidates()
if os.clock() - Core.et < 1.5 then return Core.ec end
Core.et = os.clock()
local out, seen, seenPart = {}, {}, {}
local function add(inst, name, isPrompt, need)
if seen[inst] or #out >= 150 then return end
local part = Z.partFor(inst)
if not part or seenPart[part] then return end
if not isPrompt then
local a = inst
while a and a ~= Workspace do
if a:IsA("Model") then
local h = a:FindFirstChildOfClass("Humanoid")
if h and h.Health > 0 then return end
end
if a:IsA("Tool") and a.Parent and (a.Parent:IsA("Backpack") or a.Parent:FindFirstChildOfClass("Humanoid")) then return end
a = a.Parent
end
if inst:IsA("Decal") or inst:IsA("Texture") or inst:IsA("Attachment") then return end
end
seen[inst] = true; seenPart[part] = true
local ok, why, rank = Z.eyeStatus(name)
local kind, tn = Core.eyeKind(name)
out[#out + 1] = { inst = inst, part = part, name = name, ok = ok, why = why, rank = rank, needBag = need,
kind = kind, tomoe = tn, show = Core.eyeShow(kind, tn), label = kind and Core.eyeLabel(kind, tn) or name }
end
for _, e in ipairs(interactables()) do
local d = e.inst
if d.Parent then
if d:IsA("ProximityPrompt") and d.ObjectText ~= "" and (matchAny(d.ObjectText, CFG.EyePatterns) or Core.eyeKind(d.ObjectText)) then
local need = matchAny(d.ActionText, CFG.EyeBagPattern) or smartScore(d.ActionText, { "precisa bolsa", "needs bag", "need bag" }) >= 0.8
add(d, d.ObjectText, true, need and true or false)
elseif not d:IsA("ProximityPrompt") and (matchAny(e.label, CFG.EyePatterns) or Core.eyeKind(e.label)) then
add(d, e.label, true, false)
end
end
end
for _, d in ipairs(toolDrops()) do
if d.Parent and (matchAny(d.Name, CFG.EyePatterns) or Core.eyeKind(d.Name)) then add(d, d.Name) end
end
if os.clock() - (Core.partAt or -99) > 6 then
Core.partAt = os.clock(); Core.partList = {}; Core.madaraList = {}
for _, d in ipairs(Workspace:GetDescendants()) do
if d:IsA("Model") and not Players:GetPlayerFromCharacter(d) then
if string.find(string.lower(d.Name), "madar", 1, true) then
Core.madaraList[#Core.madaraList + 1] = d
elseif #Core.madaraList < 60 and d:FindFirstChildOfClass("Humanoid") then
Core.madaraList[#Core.madaraList + 1] = d
end
end
if (d:IsA("BasePart") or d:IsA("Model")) and Core.eyeQuick(d.Name) and Core.eyeKind(d.Name)
and not d:FindFirstAncestorOfClass("Tool") and not Players:GetPlayerFromCharacter(d)
and not (d:IsA("BasePart") and d.Parent and d.Parent:IsA("Model") and matchAny(d.Parent.Name, CFG.EyePatterns)) then
Core.partList[#Core.partList + 1] = d
end
end
end
for _, d in ipairs(Core.partList or {}) do
if d.Parent then add(d, d.Name) end
end
Core.ec = out
return out
end
local eyeFail = setmetatable({}, { __mode = "k" })
eyeFailSkip = function(i) local f = eyeFail[i]; return f and (f.skip or 0) > os.clock() end
Core._scanBatch = 0
function Core.scanEye(key, objs, all)
Core.pek = Core.pek or setmetatable({}, { __mode = "k" })
Core.pekA = Core.pekA or setmetatable({}, { __mode = "k" })
local cache = all and Core.pekA or Core.pek
local e = cache[key]
local cacheTTL = 2 + math.random() * 2.5
if e and os.clock() - e.t < cacheTTL then return e.kind, e.n, e.conf end
Core._scanBatch = Core._scanBatch + 1
if Core._scanBatch > 8 then Core._scanBatch = 0; task.wait(math.random() * 0.02) end
local PRI = { rish = 0, rin = 1, tens = 1, jou = 2, mke = 2, mk = 3, byak = 4, sh = 5 }
local bk, bn, bconf
local src, bsrc = "?", nil
local hits, srcMap = {}, {}
local function chk(x, confidence)
if type(x) ~= "string" or #x > 100 then return end
local k, n = Core.eyeKind(x)
if k and (all or Core.eyeShow(k, n)) then
local c = confidence or 1
hits[k] = (hits[k] or 0) + c
srcMap[k] = srcMap[k] or {}; srcMap[k][#srcMap[k]+1] = src
if not bk or PRI[k] < PRI[bk] or (k == bk and (n or 0) > (bn or 0)) then bk, bn, bsrc, bconf = k, n, src, c end
end
end
local NEG = { [""] = true, nenhum = true, nenhuma = true, none = true, no = true, nao = true, ["false"] = true, ["0"] = true, null = true, nil_ = true, ["n a"] = true, ["-"] = true, desativado = true, disabled = true, off = true }
local _EYE_ATTR = { eye = true, eyes = true, olho = true, olhos = true, kekkei = true, kekkeigenkai = true, dojutsu = true, doujutsu = true, bloodline = true, visual = true, sharingan = true, byakugan = true, rinnegan = true, jougan = true, tenseigan = true, rinnesharingan = true, mangekyou = true, mangekyo = true, dojutsutype = true, eyetype = true, kekkeigenkatype = true }
local _WEAPON_HINT = { sword = true, blade = true, kunai = true, shuriken = true, katana = true, staff = true, bow = true, spear = true, hammer = true, axe = true, scythe = true, fan = true, espada = true, arma = true, scroll = true, pergaminho = true, jutsu = true, rasengan = true, chidori = true, fireball = true, summon = true, invocacao = true, puppet = true, marionete = true, pill = true, pilula = true, bandage = true, bandagem = true, cape = true, capa = true, robe = true, manto = true, vest = true, colete = true, headband = true, bandana = true, mask = true, mascara = true, ring = true, anel = true, cloak = true, armor = true, armadura = true, glove = true, luva = true, boot = true, bota = true, hat = true, chapeu = true }
local function isWeaponName(name)
local nl = string.lower(name)
for w in pairs(_WEAPON_HINT) do if string.find(nl, w, 1, true) then return true end end
return false
end
local function pair(k, v, conf)
local tv = type(v)
src = "attr " .. tostring(k)
if tv == "boolean" then if v then chk(k, conf) end
elseif tv == "number" then
if v > 0 then
chk(k, conf)
local kk = Core.eyeKind(k)
if kk == "sh" and v >= 1 and v <= 3 then chk(k .. " " .. v .. " tomoe", conf) end
end
elseif tv == "string" then
if NEG[normName(v)] then return end
chk(v, conf); chk(k .. " " .. v, conf)
end
end
local isPlayer = objs[1] and typeof(objs[1]) == "Instance" and objs[1]:IsA("Player")
for _, o in ipairs(objs) do
if o then
for k, v in pairs(o:GetAttributes()) do
local kl = string.lower(k)
local attrConf = _EYE_ATTR[kl] and 5 or 2
pair(k, v, attrConf)
end
local descs = o:GetDescendants()
local step = math.max(1, math.floor(#descs / (350 + math.random(0, 100))))
local n, scanned = 0, 0
for idx = 1, #descs do
local d = descs[idx]
n += 1; if scanned > 450 then break end
if isPlayer then
if d:IsA("ScreenGui") or d:IsA("BillboardGui") or d:IsA("SurfaceGui") then
-- skip + skip children
elseif d:FindFirstAncestorOfClass("ScreenGui") or d:FindFirstAncestorOfClass("BillboardGui") or d:FindFirstAncestorOfClass("SurfaceGui") then
-- skip GUI children
elseif d:IsA("StringValue") then
scanned += 1
local kl = string.lower(d.Name)
local svConf = _EYE_ATTR[kl] and 4 or 1
pair(d.Name, d.Value, svConf)
elseif d:IsA("BoolValue") then
scanned += 1
if d.Value then
local kl = string.lower(d.Name)
chk(d.Name, _EYE_ATTR[kl] and 4 or 1)
end
elseif d:IsA("Folder") and _EYE_ATTR[string.lower(d.Name)] then
scanned += 1
for _, ch in ipairs(d:GetChildren()) do
if ch:IsA("StringValue") then pair(ch.Name, ch.Value, 4)
elseif ch:IsA("BoolValue") and ch.Value then chk(ch.Name, 4) end
end
end
else
scanned += 1
src = d.ClassName .. " " .. d.Name
if d:IsA("StringValue") then pair(d.Name, d.Value, 2)
elseif d:IsA("BoolValue") then if d.Value then chk(d.Name, 2) end
elseif d:IsA("Tool") or d:IsA("Accessory") then
if not isWeaponName(d.Name) then chk(d.Name, 0.5) end
elseif d:IsA("ProximityPrompt") then chk(d.ObjectText, 3)
elseif d:IsA("TextLabel") then
-- só contar TextLabel se tiver keyword exata de olho
local tl = string.lower(d.Text)
if _EYE_ATTR[tl] or Core.eyeKind(d.Text) then chk(d.Text, 0.5) end
elseif d:IsA("BasePart") or d:IsA("Model") then
-- só contar se nome for exatamente um tipo de olho (evitar falso positivo)
if Core.eyeKind(d.Name) then chk(d.Name, 0.5) end
end
end
end
end
end
local finalConf = bk and (hits[bk] or 0) or 0
local nSources = bk and srcMap[bk] and #srcMap[bk] or 0
-- anti-falso-positivo: exigir confiança alta para players (evita detectar itens/acessórios como olhos)
if isPlayer and (finalConf < 4 or (finalConf < 6 and nSources < 2)) then bk, bn, bsrc = nil, nil, nil; finalConf = 0 end
cache[key] = { t = os.clock(), kind = bk, n = bn, src = bsrc, conf = finalConf, srcs = nSources }
return bk, bn, finalConf
end
function Core.playerEyeKind(p) return Core.scanEye(p, { p, p.Character }) end
function Core.eyeExtra()
local out = {}
for _, p in ipairs(Players:GetPlayers()) do
local c = p.Character
if p ~= LP and c then
local pr = root(c) or c.PrimaryPart or c:FindFirstChildWhichIsA("BasePart")
if pr then
local k, n, conf = Core.scanEye(p, { p, c }, true)
if k then
out[#out + 1] = { inst = p, part = pr, kind = k, tomoe = n, conf = conf, show = true, extra = true, player = p.Name, dead = not alive(c),
label = p.Name .. (alive(c) and " USA " or " (MORTO) tinha ") .. Core.eyeLabel(k, n) }
end
end
end
end
local _BSKIP = { hospital=1, house=1, casa=1, shop=1, loja=1, tower=1, torre=1, academy=1, academia=1, dojo=1, temple=1, templo=1, market=1, mercado=1, inn=1, gate=1, portao=1, hut=1, cabana=1, tent=1, tenda=1, wall=1, muralha=1, building=1, predio=1 }
for _, m in ipairs(Core.madaraList or {}) do
local mn = string.lower(m.Name)
local isBuilding = false; for bw in pairs(_BSKIP) do if string.find(mn, bw, 1, true) then isBuilding = true; break end end
local pr = m.Parent and (root(m) or m.PrimaryPart or m:FindFirstChildWhichIsA("BasePart"))
if pr and not isBuilding then
local isMadara = string.find(mn, "madar", 1, true) ~= nil
local k, n = Core.scanEye(m, { m })
if k then
out[#out + 1] = { inst = m, part = pr, kind = k, tomoe = n, show = true, extra = true,
label = Core.eyeLabel(k, n) .. " (" .. m.Name .. ")" }
elseif isMadara then
out[#out + 1] = { inst = m, part = pr, kind = "madara", show = true, extra = true, label = "Madara (olhos)" }
end
end
end
return out
end
function Z.bestEye()
local r = root(); if not r then return nil end
local nb, nr, nd, fb, fr, fd
for _, c in ipairs(eyeCandidates()) do
local ef = eyeFail[c.inst]
if c.ok and c.inst.Parent and not (ef and (ef.skip or 0) > os.clock()) then
local d = (c.part.Position - r.Position).Magnitude
if d <= (CFG.EyeNear or 150) then
if not nr or c.rank < nr or (c.rank == nr and d < nd) then nb, nr, nd = c.inst, c.rank, d end
else
if not fr or c.rank < fr or (c.rank == fr and d < fd) then fb, fr, fd = c.inst, c.rank, d end
end
end
end
if nb then return nb, nr, nd end
return fb, fr, fd
end
local features, byId = {}, {}
function Core.active()
local out = {}
for _, f in ipairs(features) do if f.on then out[#out + 1] = f.id end end
return out
end
function Core.err(id, msg)
Core.ring(Core.errs, { t = os.clock() - Core.t0, id = id, msg = string.sub(tostring(msg), 1, 240), active = table.concat(Core.active(), ",") }, 120)
end
local setFeature
local huntBusy = false
local retreatBusy = false
local Job = {}
local function def(f) features[#features + 1] = f; byId[f.id] = f; return f end
local rest = { on = false }
def { id = "retreat", label = "Fugir e esperar curar (sai do combate)", every = 0.3,
gate = function()
if not CFG.SafePoint then
local sp = Workspace:FindFirstChildWhichIsA("SpawnLocation", true)
local r = root()
if sp then CFG.SafePoint = sp.CFrame + Vector3.new(0, 5, 0)
elseif r then CFG.SafePoint = r.CFrame end
if CFG.SafePoint then note("ponto seguro automatico definido (troque na aba Teleport)") else return "sem personagem p/ definir ponto seguro" end
end
return nil
end,
stop = function() rest.on = false; retreatBusy = false end,
step = function()
local h, r = hum(), root()
if not (h and r) then return end
local now = os.clock()
if rest.on then
if h.Health <= 0 then rest.on = false; retreatBusy = false; return end
if (r.Position - CFG.SafePoint.Position).Magnitude > 40 then
local sd = (r.Position - CFG.SafePoint.Position).Magnitude
if sd > 100 then
local tw = TweenService:Create(r, TweenInfo.new(math.max(sd / 200, 0.4), Enum.EasingStyle.Linear), { CFrame = CFG.SafePoint * CFrame.new((math.random()-0.5)*1, 0, (math.random()-0.5)*1) })
tw:Play(); tw.Completed:Wait()
else r.CFrame = CFG.SafePoint * CFrame.new((math.random()-0.5)*0.6, 0, (math.random()-0.5)*0.6) end
end
local waited, frac = now - rest.t0, h.Health / h.MaxHealth
if waited >= CFG.CombatCooldown + 1 and (frac >= CFG.RetreatResume or waited >= CFG.RestMax) then
rest.on = false; retreatBusy = false
note(string.format("curado (%.0f%%): voltando", frac * 100))
end
return
end
if h.Health > 0 and h.Health / h.MaxHealth < CFG.RetreatBelow then
rest = { on = true, t0 = now }; retreatBusy = true
local rd = (r.Position - CFG.SafePoint.Position).Magnitude
if rd > 100 then
local tw = TweenService:Create(r, TweenInfo.new(math.max(rd / 200, 0.4), Enum.EasingStyle.Linear), { CFrame = CFG.SafePoint * CFrame.new((math.random()-0.5)*1, 0, (math.random()-0.5)*1) })
tw:Play(); tw.Completed:Wait()
else r.CFrame = CFG.SafePoint * CFrame.new((math.random()-0.5)*0.6, 0, (math.random()-0.5)*0.6) end
note("vida baixa: fugi e espero sair do combate (" .. CFG.CombatCooldown .. "s) p/ curar")
end
end }
local lastGround
def { id = "antifall", label = "Anti-queda (void)", every = 0.2, step = function()
local h, r = hum(), root()
if not (h and r) then return end
if h.FloorMaterial ~= Enum.Material.Air then lastGround = r.CFrame
elseif lastGround and r.Position.Y < lastGround.Position.Y - 200 then
r.AssemblyLinearVelocity = Vector3.zero
r.CFrame = lastGround * CFrame.new((math.random()-0.5)*1, 5, (math.random()-0.5)*1); note("anti-queda")
end
end }
def { id = "vacuum", label = "Coletar itens perto", every = 0.4,
step = function()
local r = root(); if not r then return end
for _, d in ipairs(toolDrops()) do
if d.Parent and not d.Parent:FindFirstChildOfClass("Humanoid") then
local h = d:FindFirstChild("Handle") or d:FindFirstChildWhichIsA("BasePart")
if h and (h.Position - r.Position).Magnitude <= CFG.VacuumRadius then
if firetouchinterest then task.wait(math.random() * 0.04); firetouchinterest(r, h, 0); firetouchinterest(r, h, 1)
else
tpTo(h.CFrame + Vector3.new(0, 2, 0)); return
end
end
end
end
end }
local iespClear, eespClear, hasBagNow, eyeFailSkip
local function espHost()
local ok, h = pcall(function() return (gethui and gethui()) or CoreGui end)
return (ok and h) or nil
end
local _hlCount = 0
local _hlMax = 28
local function hlCanCreate()
return _hlCount < _hlMax
end
local function hlTrack(hl)
if hl then _hlCount = _hlCount + 1 end
end
local function hlUntrack()
_hlCount = math.max(0, _hlCount - 1)
end
do
local iesp = {}
local function iespDrop(d)
local o = iesp[d]
if o then pcall(function() o.bb:Destroy() end); if o.hl then pcall(function() o.hl:Destroy() end) end; iesp[d] = nil end
end
function iespClear() for d in pairs(iesp) do iespDrop(d) end end
def { id = "esp_item", label = "ESP itens caidos", every = 1 + math.random() * 0.4, stop = iespClear, step = function()
local seen, r, count = {}, root(), 0
for _, d in ipairs(toolDrops()) do
if d.Parent and not d.Parent:FindFirstChildOfClass("Humanoid") and count < 40 then
local h = d:FindFirstChild("Handle") or d:FindFirstChildWhichIsA("BasePart")
if h then
count += 1; seen[d] = true
local o = iesp[d]
if not o then
local ok2, res = pcall(function()
local host = espHost()
local bb = Instance.new("BillboardGui")
bb.Name = "Decal" .. math.random(1000,9999)
bb.Size = UDim2.fromOffset(170, 26); bb.AlwaysOnTop = true; bb.Adornee = h
local ok3 = pcall(function() bb.Parent = host end)
if not ok3 then bb.Parent = h end
local tl = Instance.new("TextLabel")
tl.Size = UDim2.fromScale(1, 1); tl.BackgroundTransparency = 1; tl.TextScaled = true
tl.TextColor3 = Color3.fromRGB(120, 255, 180); tl.TextStrokeTransparency = 0
tl.Font = Enum.Font.GothamBold; tl.Parent = bb
local hl = Instance.new("Highlight")
hl.Name = "Beam" .. math.random(100,999)
hl.FillTransparency = 0.85; hl.OutlineTransparency = 0.3
hl.FillColor = Color3.fromRGB(80, 220, 140); hl.OutlineColor = Color3.fromRGB(120, 255, 180)
hl.Adornee = d
local ok5 = pcall(function() hl.Parent = host end)
if not ok5 then hl.Parent = d end
return { bb = bb, tl = tl, hl = hl }
end)
if ok2 and res then o = res; iesp[d] = o end
end
local dd = r and math.floor((h.Position - r.Position).Magnitude) or 0
o.tl.Text = "📦 " .. d.Name .. "  " .. dd .. "m"
o.tl.TextTransparency = dd > 300 and 0.35 or 0
if o.hl and o.hl.Parent then
if dd <= 200 and count <= 10 then
o.hl.Enabled = true; o.hl.FillTransparency = 0.75 + 0.15 * math.sin(os.clock() * 2.5)
else o.hl.Enabled = false end
end
end
end
end
for d in pairs(iesp) do if not seen[d] or not d.Parent then iespDrop(d) end end
end }
local eesp = {}
local function eespDrop(inst)
local o = eesp[inst]
if o then pcall(function() o.bb:Destroy() end); if o.hl then pcall(function() o.hl:Destroy() end) end; eesp[inst] = nil end
end
function eespClear() for i in pairs(eesp) do eespDrop(i) end end
Core.RARE = { rish = "[!!!!] ", rin = "[!!!] ", tens = "[!!!] ", mke = "[!!!] ", mk = "[!!] ", madara = "[!!] ", jou = "[!!] ", byak = "[!] ", sh = "[!] " }
Core.EICON = { rish = "👁‍🗨", rin = "🟣", tens = "🔵", mk = "🔴", mke = "❤‍🔥", sh = "🟢", byak = "⚪", madara = "🟡", jou = "💎" }
Z.DIRS = { "a frente", "frente-direita", "a direita", "tras-direita", "atras", "tras-esquerda", "a esquerda", "frente-esquerda" }
function Z.dirText(r, p)
local cam = Workspace.CurrentCamera
if not (cam and r) then return "" end
local d = p - r.Position
local lk = cam.CFrame.LookVector
local f = Vector3.new(lk.X, 0, lk.Z)
if f.Magnitude < 0.01 then return "" end
f = f.Unit
local rt = f:Cross(Vector3.yAxis)
local a = math.deg(math.atan2(d:Dot(rt), d:Dot(f)))
local txt = Z.DIRS[math.floor((a + 22.5) / 45) % 8 + 1]
if d.Y > 15 then txt = txt .. ", acima" elseif d.Y < -15 then txt = txt .. ", abaixo" end
return txt
end
def { id = "esp_eyes", label = "ESP olhos (todos, menos Sharingan 1-2 tomoes)", every = 0.8 + math.random() * 0.5, stop = eespClear, step = function()
local seen, r = {}, root()
local list, shown = {}, {}
for _, c in ipairs(eyeCandidates()) do
list[#list + 1] = c
if c.show and c.kind then shown[#shown + 1] = c end
end
for _, c in ipairs(Core.eyeExtra()) do
local dup = false
for _, o in ipairs(shown) do
if o.kind == c.kind and (o.part.Position - c.part.Position).Magnitude < 10 then dup = true; break end
end
if not dup then list[#list + 1] = c end
end
for _, c in ipairs(list) do
if not c.extra and not c.chao and c.kind then c.chao = true; c.label = "NO CHAO: " .. c.label end
end
local counts, nearest, nd = {}, nil, math.huge
local _RARE_SET = { rish=true, rin=true, tens=true, mke=true, mk=true, madara=true, jou=true }
if r and #list > 80 then
local function rk(c) return _RARE_SET[c.kind] and 0 or 1 end
table.sort(list, function(a, b)
local ra, rb = rk(a), rk(b)
if ra ~= rb then return ra < rb end
return (a.part.Position - r.Position).Magnitude < (b.part.Position - r.Position).Magnitude
end)
for i = #list, 81, -1 do list[i] = nil end
end
local eyeTotal = 0
for _, c in ipairs(list) do
local kindOn = c.kind == nil or CFG.EyeKinds[c.kind] ~= false
local dist = r and (c.part.Position - r.Position).Magnitude or 0
if c.show and kindOn and c.inst and c.inst.Parent and c.part and c.part.Parent and (CFG.EyeEspDist <= 0 or dist <= CFG.EyeEspDist) then
seen[c.inst] = true; eyeTotal = eyeTotal + 1
counts[c.kind or "?"] = (counts[c.kind or "?"] or 0) + 1
if dist < nd then nd, nearest = dist, c end
local rare = _RARE_SET[c.kind] or false
local col = Core.eyeColor(c.kind, c.tomoe)
local icon = Core.EICON[c.kind] or "?"
local o = eesp[c.inst]
if not o then
local ok2e, res = pcall(function()
local host = espHost()
local _bb = Instance.new("BillboardGui")
_bb.Name = _rn[math.random(#_rn)] .. math.random(1000,9999)
_bb.AlwaysOnTop = true; _bb.LightInfluence = 0
_bb.StudsOffset = Vector3.new(0, 2.5, 0)
_bb.Adornee = c.part; _bb.MaxDistance = 2500
local ok3e = pcall(function() _bb.Parent = host end)
if not ok3e then _bb.Parent = c.part end
local _tl = Instance.new("TextLabel")
_tl.Name = _rn[math.random(#_rn)]; _tl.Size = UDim2.fromScale(1, 0.45); _tl.Position = UDim2.fromScale(0, 0)
_tl.BackgroundTransparency = 1; _tl.TextScaled = true
_tl.Font = Enum.Font.GothamBold; _tl.TextStrokeTransparency = 0; _tl.TextStrokeColor3 = Color3.fromRGB(0,0,0); _tl.Parent = _bb
local _tl2 = Instance.new("TextLabel")
_tl2.Name = _rn[math.random(#_rn)]; _tl2.Size = UDim2.fromScale(1, 0.3); _tl2.Position = UDim2.fromScale(0, 0.45)
_tl2.BackgroundTransparency = 1; _tl2.TextScaled = true
_tl2.Font = Enum.Font.Gotham; _tl2.TextStrokeTransparency = 0.1; _tl2.TextStrokeColor3 = Color3.fromRGB(0,0,0)
_tl2.TextColor3 = Color3.fromRGB(200, 200, 210); _tl2.Parent = _bb
-- barra de proximidade
local _proxBg = Instance.new("Frame")
_proxBg.Name = _rn[math.random(#_rn)]; _proxBg.Size = UDim2.new(0.85, 0, 0, 5); _proxBg.Position = UDim2.new(0.075, 0, 0.82, 0)
_proxBg.BackgroundColor3 = Color3.fromRGB(25, 25, 30); _proxBg.BorderSizePixel = 0; _proxBg.Parent = _bb
Instance.new("UICorner", _proxBg).CornerRadius = UDim.new(0, 2)
local _proxF = Instance.new("Frame")
_proxF.Name = _rn[math.random(#_rn)]; _proxF.Size = UDim2.fromScale(1, 1); _proxF.BorderSizePixel = 0; _proxF.Parent = _proxBg
_proxF.BackgroundColor3 = Color3.fromRGB(100, 200, 255)
Instance.new("UICorner", _proxF).CornerRadius = UDim.new(0, 2)
return { bb = _bb, tl = _tl, tl2 = _tl2, proxF = _proxF }
end)
if ok2e and res then
o = res; o._firstSeen = os.clock(); eesp[c.inst] = o
if (rare or c.chao) and CFG.EyeEspAlert then
local src = c.player and "JOGADOR" or (c.chao and "CAIDO" or "RARO")
local msg = src .. ": " .. c.label .. " a " .. math.floor(dist) .. "m (" .. Z.dirText(r, c.part.Position) .. ")"
note(msg); Z.bannerEye(msg, 12)
end
end
end
if o then
o.bb.Adornee = c.part
o.bb.Size = rare and UDim2.fromOffset(400, 80) or UDim2.fromOffset(300, 55)
if c.player and o.who and o.who ~= c.label and CFG.EyeEspAlert then
note("OLHOS MUDARAM: " .. c.label); Z.bannerEye("OLHOS: " .. c.label, 8)
end
o.who = c.player and c.label or nil
o.tl.TextColor3 = col
o.tl.TextTransparency = 0
o.tl.Font = rare and Enum.Font.GothamBlack or Enum.Font.GothamBold
local dtxt = math.floor(dist) .. "m"
local dir = Z.dirText(r, c.part.Position)
local flags = ""
if c.needBag and hasBagNow and not hasBagNow() then flags = flags .. " [sem bolsa]" end
if eyeFailSkip and eyeFailSkip(c.inst) then flags = flags .. " [skip]" end
if c.dead then flags = flags .. " [morto]" end
if c.chao then flags = flags .. " [chao]" end
local confTxt = ""
if c.player and c.conf then
confTxt = c.conf >= 4 and " ✓" or (c.conf >= 2 and " ~" or " ?")
end
o.tl.Text = icon .. " " .. c.label .. confTxt .. flags
local timeTxt = ""
if o._firstSeen then
local elapsed = os.clock() - o._firstSeen
if elapsed < 60 then timeTxt = string.format(" %ds", elapsed)
elseif elapsed < 3600 then timeTxt = string.format(" %dm", elapsed / 60)
end
end
local line2 = dtxt .. timeTxt .. (dir ~= "" and (" " .. dir) or "")
if c.player then
line2 = line2 .. " | " .. c.player
local ok2p, oh = pcall(HUD.overhead, Players:FindFirstChild(c.player))
local pVila = (ok2p and oh and oh.village) and oh.village or nil
if pVila then line2 = line2 .. " [" .. pVila .. "]" end
elseif c.chao and dist < 50 then
line2 = line2 .. " ⚡PERTO"
end
o.tl2.Text = line2
-- atualizar barra de proximidade
if o.proxF then
local maxEyeDist = CFG.EyeEspDist > 0 and CFG.EyeEspDist or 800
local proxPct = math.clamp(1 - (dist / maxEyeDist), 0, 1)
o.proxF.Size = UDim2.fromScale(proxPct, 1)
o.proxF.BackgroundColor3 = dist < 50 and Color3.fromRGB(0, 255, 100) or (dist < 200 and Color3.fromRGB(100, 200, 255) or Color3.fromRGB(180, 180, 200))
end
if rare and CFG.EyeEspHL then
if not o.hl then
pcall(function()
local host = espHost()
local _hl = Instance.new("Highlight")
_hl.Name = "Mesh" .. math.random(1000,9999)
_hl.FillTransparency = 0.5; _hl.OutlineTransparency = 0
_hl.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
_hl.Adornee = c.part
local ok6 = pcall(function() _hl.Parent = host end)
if not ok6 then _hl.Parent = c.part end
o.hl = _hl
end)
end
if o.hl then
o.hl.FillColor = col; o.hl.OutlineColor = col; o.hl.Adornee = c.part
o.hl.FillTransparency = 0.3 + 0.3 * math.sin(os.clock() * 3)
o.hl.OutlineTransparency = 0.05 + 0.1 * math.sin(os.clock() * 4)
end
elseif o.hl then pcall(function() o.hl:Destroy() end); o.hl = nil end
end
end
end
for i in pairs(eesp) do if not seen[i] then eespDrop(i) end end
local pl, dr, items = {}, {}, {}
for _, c in ipairs(list) do
if seen[c.inst] then
local dd = r and (c.part.Position - r.Position).Magnitude or 0
local pri = (c.kind == "rish" or c.kind == "rin" or c.kind == "tens" or c.kind == "mke") and 0 or (_RARE_SET[c.kind] and 1 or 2)
items[#items + 1] = { text = c.label .. "  " .. math.floor(dd) .. "m " .. Z.dirText(r, c.part.Position), part = c.part, d = dd,
pri = pri, chao = c.chao, player = c.player, kind = c.kind }
local t = c.label .. " " .. math.floor(dd) .. "m " .. Z.dirText(r, c.part.Position)
if c.player then pl[#pl + 1] = t elseif c.chao then dr[#dr + 1] = t end
end
end
table.sort(items, function(a, b) if a.pri ~= b.pri then return a.pri < b.pri end return a.d < b.d end)
if Z.eyeListFill and os.clock() - (Z.eyeLT or 0) > 3 then Z.eyeLT = os.clock(); pcall(Z.eyeListFill, items) end
Core.eyeSum = { items = items, players = pl, drops = dr, counts = counts, total = eyeTotal, nearest = nearest and (nearest.label .. " " .. math.floor(nd) .. "m " .. Z.dirText(r, nearest.part.Position)) or nil, at = os.clock() }
end }
end
Z.DIGITS = { ["0"] = "Zero", ["1"] = "One", ["2"] = "Two", ["3"] = "Three", ["4"] = "Four",
["5"] = "Five", ["6"] = "Six", ["7"] = "Seven", ["8"] = "Eight", ["9"] = "Nine" }
local function tapKey(name)
local ok, code = pcall(function() return Enum.KeyCode[Z.DIGITS[name] or string.upper(name)] end)
if not ok or not code then note("tecla invalida: " .. tostring(name)); return end
local vim = _VIM
Guide.winScript = os.clock() + 0.7; Guide.scriptUntil = os.clock() + 0.25
vim:SendKeyEvent(true, code, false, game); task.wait(0.03 + math.random() * 0.04); vim:SendKeyEvent(false, code, false, game)
end
local HUD = {}
local Spawn = { names = {}, kages = {}, dirty = false, on = false }
local Mode = { on = false, at = 0 }
do
local function PG() return LP:FindFirstChildOfClass("PlayerGui") end
local function shown(g)
local o = g
while o do
if o:IsA("GuiObject") and not o.Visible then return false end
if o:IsA("ScreenGui") then return o.Enabled end
o = o.Parent
end
return true
end
local function clean(t)
t = string.gsub(t or "", "<[^>]+>", "")
t = string.gsub(t, "^%s+", ""); t = string.gsub(t, "%s+$", "")
return t
end
local lc, lcAt = {}, 0
local function allLabels()
if os.clock() - lcAt < 0.4 then return lc end
local out, n = {}, 0
local pg = PG()
if pg then
for _, sg in ipairs(pg:GetChildren()) do
if not (gui and sg == gui) then
for _, d in ipairs(sg:GetDescendants()) do
n += 1; if n > 20000 then break end
if (d:IsA("TextLabel") or d:IsA("TextButton")) and d.Text ~= "" then out[#out + 1] = d end
end
end
end
end
lc, lcAt = out, os.clock()
return out
end
HUD.shown, HUD.clean, HUD.labels = shown, clean, allLabels
local function isPop(t) local n = normName(t); return string.match(n, "^popula") ~= nil or string.match(n, "^population") ~= nil end
local function isKage(t) return string.match(normName(t), "^%a*kage ") ~= nil end
function Spawn.scan()
local ls = allLabels()
local pops = {}
for _, l in ipairs(ls) do if l:IsA("TextLabel") and isPop(l.Text) then pops[#pops + 1] = l end end
if #pops < 2 then return nil end
local pg = PG()
local items = {}
for i, pl in ipairs(pops) do
local card, o = nil, pl.Parent
while o and o ~= pg do
local cnt = 0
for _, d in ipairs(o:GetDescendants()) do
if d:IsA("TextLabel") and isPop(d.Text) then cnt += 1; if cnt > 1 then break end end
end
if cnt > 1 then break end
if o:IsA("GuiObject") then card = o end
o = o.Parent
end
if card then
local name, kage, sel, top = nil, nil, false, math.huge
for _, d in ipairs(card:GetDescendants()) do
if d:IsA("TextLabel") or d:IsA("TextButton") then
local t = clean(d.Text)
if t ~= "" then
local n = normName(t)
if isKage(t) then kage = t
elseif isPop(t) then
elseif n == "selecionado" or n == "selected" then sel = sel or shown(d)
elseif not string.match(n, "^%d+$") then
local y = d.AbsolutePosition.Y
if y < top then top = y; name = t end
end
end
end
end
items[#items + 1] = { b = card, i = i, name = name or ("vila " .. i), kage = kage, pop = clean(pl.Text), sel = sel, vis = shown(card) }
end
end
if #items < 2 then return nil end
table.sort(items, function(a, b)
local ax, bx = a.b.AbsolutePosition.X, b.b.AbsolutePosition.X
if ax ~= bx then return ax < bx end
return a.i < b.i
end)
local join, vis = nil, true
for _, l in ipairs(ls) do
if l:IsA("TextButton") and shown(l) then
local n = normName(l.Text)
if string.match(n, "^junte se") or string.match(n, "^join ") then join = l; break end
end
end
local nm, kg = {}, {}
for _, it in ipairs(items) do
nm[#nm + 1] = it.name; kg[it.name] = it.kage
if not it.vis then vis = false end
end
local key = table.concat(nm, "|")
if key ~= Spawn.key then Spawn.key = key; Spawn.names = nm; Spawn.kages = kg; Spawn.dirty = true end
return { items = items, join = join, visible = vis }
end
function Spawn.click(b, forceReal)
if not (b and b.Parent) then return false end
if getconnections and not forceReal and b:IsA("GuiButton") then
local did = false
pcall(function()
for _, sig in ipairs({ b.MouseButton1Click, b.Activated, b.MouseButton1Down, b.MouseButton1Up }) do
for _, c in ipairs(getconnections(sig)) do pcall(function() c:Fire() end); did = true end
end
end)
if did then return true end
end
return pcall(function()
local vim = _VIM
local gi = game:GetService("GuiService"):GetGuiInset()
local p, s = b.AbsolutePosition, b.AbsoluteSize
local sg = b:FindFirstAncestorOfClass("ScreenGui")
local dy = (sg and not sg.IgnoreGuiInset) and gi.Y or 0
local x, y = p.X + s.X / 2, p.Y + s.Y / 2 + dy
vim:SendMouseMoveEvent(x, y, game); task.wait(0.06 + (math.random()-0.5)*0.036)
vim:SendMouseButtonEvent(x, y, 0, true, game, 1); task.wait(0.07 + (math.random()-0.5)*0.042)
vim:SendMouseButtonEvent(x, y, 0, false, game, 1)
end)
end
function Spawn.choose(items)
local pref = tostring(CFG.SpawnVillage or "")
local n = #items
if n == 0 then return nil end
if pref == "" then return items[1] end
local np = normName(pref)
if pref == "?" or np == "aleatoria" or np == "random" then return items[math.random(n)] end
local k = tonumber(pref)
if k and items[k] then return items[k] end
local best, bs = nil, 0.55
for _, it in ipairs(items) do
local s = smartScore(it.name, { pref })
if it.kage then s = math.max(s, smartScore(it.kage, { pref }) * 0.9) end
if s > bs then best, bs = it, s end
end
return best or items[1]
end
function Spawn.pick(res, forceReal)
local it = Spawn.choose(res.items)
if not it then return false end
Spawn.click(it.b, forceReal)
task.wait(0.4 + math.random() * 0.2)
local r2 = Spawn.scan() or res
local picked = false
for _, x in ipairs(r2.items) do if x.name == it.name and x.sel then picked = true end end
if not picked then Spawn.click(it.b, true); task.wait(0.4 + math.random() * 0.2); r2 = Spawn.scan() or r2 end
local j = r2.join or res.join
if j and j.Parent then Spawn.click(j, forceReal) end
return true, it.name
end
local MENU_BTN = { "jogar", "play", "jogar novamente", "play again", "reviver", "respawn", "renascer", "continuar", "nova vida", "novo jogo", "new life", "new game", "reaparecer", "nascer", "comecar", "iniciar" }
function Spawn.menuBtn()
for _, l in ipairs(allLabels()) do
if l:IsA("TextButton") and shown(l) then
local n = normName(l.Text)
for _, w in ipairs(MENU_BTN) do if n == w then return l end end
end
end
return nil
end
function Spawn.watch()
if Spawn.on then return end
Spawn.on = true; Spawn.tok = (Spawn.tok or 0) + 1
local my = Spawn.tok
task.spawn(function()
while Spawn.on and Spawn.tok == my do
pcall(Spawn.scan)
task.wait(#Spawn.names > 0 and 6 or 2)
end
end)
end
function HUD.overhead(p)
local c = p.Character
if not c then return nil end
local lines, n = {}, 0
for _, d in ipairs(c:GetDescendants()) do
n += 1; if n > 500 then break end
if d:IsA("TextLabel") and d.Text ~= "" then
for ln in string.gmatch(clean(d.Text) .. "\n", "(.-)\n") do
ln = clean(ln)
if ln ~= "" then lines[#lines + 1] = ln end
end
end
end
if #lines == 0 then return nil end
local oh = { lines = lines }
for _, t in ipairs(lines) do
t = string.gsub(t, "\194\183", "|"); t = string.gsub(t, "\226\128\162", "|")
local left, right = string.match(t, "^(.-)%s*|%s*(.+)$")
if left then
local rl = string.lower(right)
if string.match(rl, "^idade") or string.match(rl, "^age") then
oh.age = tonumber(string.match(right, "(%d+)"))
oh.tag = left
oh.clan = string.match(left, "^%S+%s+(.+)$")
elseif string.match(right, "^%d+'%d") or string.match(right, "^%d+[%.,]%d+") then
oh.job = left
elseif not oh.village then
oh.village, oh.rank = left, right
end
end
end
return oh
end
local EUK = { atributo = "atributo", trait = "atributo", attribute = "atributo", forca = "forca", strength = "forca", saude = "saude",
health = "saude", chakra = "chakra", altura = "altura", height = "altura", cla = "cla", clan = "cla", rinnegan = "rinnegan" }
local ATTR = { atributo = true, trait = true, attribute = true, traits = false }
function HUD.atributo()
for _, l in ipairs(allLabels()) do
if l:IsA("TextLabel") and ATTR[normName(l.Text)] and l.Parent then
for _, sib in ipairs(l.Parent:GetChildren()) do
if sib ~= l and sib:IsA("TextLabel") and clean(sib.Text) ~= "" then return { val = clean(sib.Text), vis = shown(l) } end
end
end
end
return nil
end
function HUD.eu()
local boxes = {}
for _, l in ipairs(allLabels()) do
if l:IsA("TextLabel") then
local k = EUK[normName(l.Text)]
local card = l.Parent
if k and card then
local val
for _, s in ipairs(card:GetChildren()) do
if s ~= l and s:IsA("TextLabel") and s.Text ~= "" then val = clean(s.Text); break end
end
local grid = card.Parent
if val and grid then
local b = boxes[grid]
if not b then b = { vals = {}, n = 0, vis = shown(l) }; boxes[grid] = b end
if not b.vals[k] then b.n += 1 end
b.vals[k] = val
end
end
end
end
local best
for _, b in pairs(boxes) do if b.n >= 4 and (not best or b.n > best.n) then best = b end end
return best
end
function HUD.chakra()
local ck = HUD._ck
if not (ck and ck.fill.Parent and ck.bg.Parent) then
HUD._ck = nil
for _, l in ipairs(allLabels()) do
local n = normName(l.Text)
if l:IsA("TextLabel") and string.match(n, "^chakra") and n ~= "chakra" and shown(l) then
local o = l.Parent
for _ = 1, 3 do
if not o then break end
local bars = {}
for _, d in ipairs(o:GetDescendants()) do
if d:IsA("Frame") and d.AbsoluteSize.Y >= 1 and d.AbsoluteSize.Y <= 16 and d.AbsoluteSize.X > 30 then bars[#bars + 1] = d end
end
if #bars >= 1 then
local fill, bg, bl = nil, nil, -2
for _, f in ipairs(bars) do
local col = f.BackgroundColor3
local blue = col.B - col.R
if blue > bl then fill, bl = f, blue end
if not bg or f.AbsoluteSize.X > bg.AbsoluteSize.X then bg = f end
end
if fill == bg then bg = fill.Parent end
if fill and bg and bg:IsA("GuiObject") then HUD._ck = { fill = fill, bg = bg }; break end
end
o = o.Parent
end
if HUD._ck then break end
end
end
ck = HUD._ck
end
if not ck then return nil end
local w = ck.bg.AbsoluteSize.X
if w <= 0 then return nil end
return math.clamp(ck.fill.AbsoluteSize.X / w, 0, 1)
end
function HUD.chakraReader() local f = HUD.chakra(); if f then return f * 100, 100 end; return nil end
function HUD.mode()
local key = string.upper(tostring(CFG.ModeKey or "E"))
for _, l in ipairs(allLabels()) do
if l:IsA("TextLabel") and shown(l) then
local t = clean(l.Text)
local rest = string.match(t, "^" .. key .. "%s+(.+)$")
if rest and #t < 90 and (string.find(rest, "[%+\194\183|]") or string.find(string.lower(rest), "eye") or string.find(string.lower(rest), "gan")) then
return { text = t, timer = tonumber(string.match(rest, "(%d+)%s*s$")), modes = rest }
end
end
end
return nil
end
function Mode.state()
local m = HUD.mode()
if not m then return "unknown" end
return m.timer and "busy" or "ready", m
end
function Mode.press(force)
if not (CFG.UseMode and CFG.ModeKey and CFG.ModeKey ~= "") then return false end
local now = os.clock()
if not force and now - Mode.at < 2.5 then return false end
if not force then
local st = Mode.state()
if st == "busy" then Mode.on = true; return false end
if st == "unknown" then
if Mode.on and (CFG.ModeEvery or 0) <= 0 then return false end
if Mode.on and now - Mode.at < CFG.ModeEvery then return false end
end
end
Mode.on, Mode.at = true, now
tapKey(CFG.ModeKey)
return true
end
end
local stealthPaused, stealthSeen = false, 0
local AUTO = { kill = true, pvp = true, boss = true, eyes = true, eyelevel = true, genes = true, macro = true,
autojutsu = true, vacuum = true, farm_wood = true, farm_stone = true, farm_bone = true, farm_rope = true,
farm_cloth = true }
local stealthActive = false
local diveDown, diveUp = function() end, function() end
def { id = "stealth", label = "Modo discreto (player perto)", every = 0.4,
stop = function() stealthPaused = false; stealthActive = false; diveUp() end,
step = function()
local r, now, near = root(), os.clock(), nil
if not r then return end
for _, p in ipairs(Players:GetPlayers()) do
local t = p ~= LP and root(p.Character)
if t and (t.Position - r.Position).Magnitude <= CFG.StealthRadius then near = p; break end
end
if near then
stealthSeen = now
if not stealthActive then
stealthActive = true; stealthPaused = true
note("discreto: " .. near.Name .. " perto")
if CFG.StealthMode ~= "pause" then diveDown() end
if CFG.HideKey then tapKey(CFG.HideKey) end
if CFG.StealthFlee and CFG.SafePoint and CFG.StealthMode == "pause" then
local fd = (r.Position - CFG.SafePoint.Position).Magnitude
if fd > 100 then
local tw = TweenService:Create(r, TweenInfo.new(math.max(fd / 200, 0.4), Enum.EasingStyle.Linear), { CFrame = CFG.SafePoint * CFrame.new((math.random()-0.5)*1, 0, (math.random()-0.5)*1) })
tw:Play(); tw.Completed:Wait()
else r.CFrame = CFG.SafePoint * CFrame.new((math.random()-0.5)*0.6, 0, (math.random()-0.5)*0.6) end
end
end
elseif stealthActive and now - stealthSeen > CFG.StealthResume then
stealthActive = false; stealthPaused = false; diveUp()
note("discreto: area livre, voltando")
end
end }
local alertHook, doSave, legacyState, eyeAlertHook = nil, nil, function() return "off" end, function() end
local saveAct = {}
function Z.bannerEye(t, secs) if eyeAlertHook then pcall(eyeAlertHook, t, secs) end end
do
local legacy = { state = "off" }
legacyState = function() return legacy.state end
local function inventoryHas(term)
local pats = { term }
for _, c in ipairs({ LP.Backpack, LP.Character }) do
if c then
for _, t in ipairs(c:GetChildren()) do
if t:IsA("Tool") and matchAny(t.Name, pats) then return true end
end
end
end
return false
end
local function goalsReady()
return #CFG.Goals > 0 or (#CFG.WantedGenes > 0 and CFG.GeneReader ~= nil) or CFG.GoalCheck ~= nil
end
local function goalsDone()
if not goalsReady() then return false end
for _, g in ipairs(CFG.Goals) do if not inventoryHas(g) then return false end end
if #CFG.WantedGenes > 0 and CFG.GeneReader then
local ok, v = pcall(CFG.GeneReader)
if not (ok and v and matchAny(tostring(v), CFG.WantedGenes)) then return false end
end
if CFG.GoalCheck then
local ok, v = pcall(CFG.GoalCheck)
if not (ok and v) then return false end
end
return true
end
local function ageNumber()
local m = string.match(Z.ageOf(LP), "%d+%.?%d*")
return m and tonumber(m) or nil
end
function doSave()
local act = CFG.SaveCharacter
if not act and saveAct.r then
act = function() saveAct.r:FireServer(table.unpack(saveAct.args, 1, saveAct.args.n)) end
end
if not act then note("metodo de salvar nao configurado: grave a acao na aba Legado"); return false end
local ok, e = pcall(act)
note(ok and "Personagem salvo (acao enviada)" or ("Erro ao salvar: " .. tostring(e)))
return ok
end
local function groundBelow(pos)
local params = RaycastParams.new()
params.FilterDescendantsInstances = { LP.Character }
params.FilterType = Enum.RaycastFilterType.Exclude
local hit = Workspace:Raycast(pos + Vector3.new(0, 5, 0), Vector3.new(0, -1000, 0), params)
return hit and hit.Position or pos
end
local function holdBV(r)
local bv = mkBV(nil, {})
-- name set by mkBV
bv.MaxForce = V3one * (4.5e4 + math.random()*1e4); bv.Velocity = V3zero; bv.Parent = r
legacy.bv = bv
end
local function startHide()
local r = root(); if not r then return false end
legacy.home = r.CFrame
local g = groundBelow(r.Position)
local hd = CFG.HideDepth + math.random(0, 10)
legacy.hold = CFrame.new(g.X + (math.random()-0.5)*2, g.Y - hd, g.Z + (math.random()-0.5)*2)
legacy.noclipWasOn = byId.noclip.on
setFeature(byId.noclip, true)
pcall(function() for _, p in ipairs(LP.Character:GetDescendants()) do if p:IsA("BasePart") then p.CanCollide = false end end end)
r.CFrame = legacy.hold
holdBV(r)
return true
end
diveDown = function()
if legacy.hold or (legacy.state ~= "off" and legacy.state ~= "monitor") then return end
if startHide() then legacy.diving = true end
end
local function stopHide()
pcall(function() if legacy.bv then legacy.bv:Destroy() end end); legacy.bv = nil
if not legacy.noclipWasOn then setFeature(byId.noclip, false) end
local r = root()
if r and legacy.home then r.CFrame = legacy.home end
legacy.hold, legacy.home = nil, nil
end
diveUp = function() if legacy.diving then legacy.diving = false; stopHide() end end
function Z.legacyRelease()
pcall(function() if legacy.bv then legacy.bv:Destroy() end end); legacy.bv = nil
if not legacy.noclipWasOn and byId.noclip then setFeature(byId.noclip, false) end
legacy.hold, legacy.home, legacy.awayPos = nil, nil, nil
end
function Z.legacyGrid()
local now = os.clock()
if legacy.grid and now - legacy.gridAt < 90 then return legacy.grid end
local r = root(); if not r then return legacy.grid or {} end
local x0, x1, z0, z1, y1, n = 1e9, -1e9, 1e9, -1e9, r.Position.Y, 0
for _, e in ipairs(interactables()) do
local cf = e.inst.Parent and posOf(e.inst)
if cf and n < 4000 then
local p = cf.Position; n += 1
if p.X < x0 then x0 = p.X end; if p.X > x1 then x1 = p.X end
if p.Z < z0 then z0 = p.Z end; if p.Z > z1 then z1 = p.Z end
if p.Y > y1 then y1 = p.Y end
end
end
if n < 8 then x0, x1, z0, z1 = r.Position.X - 1500, r.Position.X + 1500, r.Position.Z - 1500, r.Position.Z + 1500 end
local mx, mz = (x1 - x0) * 0.05 + 20, (z1 - z0) * 0.05 + 20
x0, x1, z0, z1 = x0 - mx, x1 + mx, z0 - mz, z1 + mz
local params = RaycastParams.new()
params.FilterDescendantsInstances = { LP.Character }
params.FilterType = Enum.RaycastFilterType.Exclude
local pts, N = {}, 14
for i = 0, N - 1 do
for j = 0, N - 1 do
local x, z = x0 + (x1 - x0) * (i + 0.5) / N, z0 + (z1 - z0) * (j + 0.5) / N
local hit = Workspace:Raycast(Vector3.new(x, y1 + 400, z), Vector3.new(0, -(y1 + 3000), 0), params)
if hit and hit.Material ~= Enum.Material.Water then
local m = hit.Instance:FindFirstAncestorOfClass("Model")
if not (m and m:FindFirstChildOfClass("Humanoid")) then pts[#pts + 1] = hit.Position + Vector3.new(0, 3, 0) end
end
if (i * N + j) % 40 == 39 then task.wait() end
end
end
legacy.grid, legacy.gridAt = pts, os.clock()
legacy.center = Vector3.new((x0 + x1) / 2, 0, (z0 + z1) / 2)
return pts
end
function Z.legacyAway()
local r = root(); if not r then return end
local others = {}
for _, p in ipairs(Players:GetPlayers()) do
if p ~= LP then
local pr = root(p.Character)
if pr and alive(p.Character) then others[#others + 1] = pr.Position end
end
end
local function minD(pos)
local m = 1e9
for _, o in ipairs(others) do local d = (o - pos).Magnitude; if d < m then m = d end end
return m
end
local cur = minD(r.Position)
if legacy.awayPos and cur >= CFG.AwayDist then
Z.why("legacy", string.format("longe de players (mais perto: %s)", cur > 1e8 and "ninguem visivel" or (math.floor(cur) .. " studs")))
return
end
local pts = Z.legacyGrid()
local best, bs
for _, p in ipairs(pts) do
local s = math.min(minD(p), 3000) + (legacy.center and (p - legacy.center).Magnitude * 0.1 or 0)
if not bs or s > bs then best, bs = p, s end
end
if not best then Z.why("legacy", "nenhum ponto de chao valido no mapa"); return end
if legacy.awayPos and minD(best) < cur + 40 then
Z.why("legacy", "player perto, mas nao ha lugar bem mais longe que aqui"); return
end
legacy.awayPos = best
tpTo(CFrame.new(best))
note(string.format("legado: indo ao ponto mais longe de players (%d studs do mais perto)", math.floor(math.min(minD(best), 9999))))
Z.why("legacy", string.format("fugiu para um ponto a %d studs do player mais perto", math.floor(math.min(minD(best), 9999))))
end
def { id = "legacy", label = "Esconder e esperar a idade alvo", every = 0.5,
gate = function() return nil end,
start = function() legacy.state = "monitor"; legacy.alertAt = 0; legacy.ageWarned = false; legacy.autoTried = false; legacy.awayPos = nil end,
stop = function()
if legacy.state == "hiding" or legacy.state == "alert" or legacy.state == "done" then stopHide() end
legacy.state = "off"
if alertHook then alertHook(nil) end
end,
step = function()
if legacy.state == "monitor" then
if (not goalsReady()) or goalsDone() then
note(goalsReady() and "metas concluidas: escondendo embaixo da terra" or "escondendo embaixo da terra ate a idade " .. tostring(CFG.TargetAge))
for id in pairs(AUTO) do if byId[id] and byId[id].on then setFeature(byId[id], false) end end
if startHide() then legacy.state = "hiding" end
end
return
end
local r = root()
if r and legacy.hold then
if not (legacy.bv and legacy.bv.Parent) then holdBV(r) end
if (r.Position - legacy.hold.Position).Magnitude > 4 then
r.CFrame = legacy.hold; r.AssemblyLinearVelocity = Vector3.zero
end
end
if legacy.state == "hiding" then
local age = ageNumber()
if not age then
if not legacy.ageWarned then legacy.ageWarned = true; note("idade desconhecida: use Auto-detectar idade na aba Debug") end
elseif age >= CFG.TargetAge then
legacy.state = "alert"; legacy.alertAt = 0
if CFG.LegacyAway then Z.legacyRelease() end
end
end
if legacy.state == "alert" then
if os.clock() - legacy.alertAt > 30 then
legacy.alertAt = os.clock()
note("ALERTA: idade " .. CFG.TargetAge .. " atingida. Autorize salvar o personagem.")
if alertHook then
alertHook("Chegou a " .. CFG.TargetAge .. " anos.\nSalvar o personagem agora?",
function() if doSave() then legacy.state = "done"; alertHook(nil) end end,
function() legacy.alertAt = os.clock() + 600; alertHook(nil) end)
end
end
if CFG.AutoSaveAuthorized and not legacy.autoTried then
legacy.autoTried = true
if doSave() then legacy.state = "done"; if alertHook then alertHook(nil) end end
end
end
if CFG.LegacyAway and (legacy.state == "alert" or legacy.state == "done") then Z.legacyAway() end
end }
end
Z.lastFight = 0
function Z.holdKey(name, down)
local ok, code = pcall(function() return Enum.KeyCode[Z.DIGITS[name] or string.upper(name)] end)
if ok and code then pcall(function() _VIM:SendKeyEvent(down, code, false, game) end) end
end
function Z.chakraNow()
local ok, c, m = pcall(CFG.ChakraReader or HUD.chakraReader)
if not ok or type(c) ~= "number" then return nil end
if type(m) == "number" and m > 0 then Z.cmax = m else Z.cmax = math.max(Z.cmax or 0, c) end
if c <= 0 then return 0 end
return (Z.cmax or 0) > 0 and c / Z.cmax or nil
end
function Z.chargeStop()
if Z.charging and CFG.ChargeKey then Z.holdKey(CFG.ChargeKey, false) end
Z.charging = nil
end
function Z.chargeStep()
local now, fr = os.clock(), Z.chakraNow()
if Z.charging then
if (fr and fr >= CFG.ChakraResume) or (not fr and now - Z.charging > 6) or now - Z.charging > 15 then Z.chargeStop(); return false end
return true
end
if fr and fr <= CFG.ChakraLow then
Z.charging = now
if CFG.ChargeFn then pcall(CFG.ChargeFn) elseif CFG.ChargeKey then Z.holdKey(CFG.ChargeKey, true) end
note("chakra baixo: recarregando primeiro (tecla " .. tostring(CFG.ChargeKey) .. ")")
return true
end
return false
end
def { id = "autojutsu", label = "Auto jutsu (1-4) + modo (E)", every = 0.2,
gate = function()
if #CFG.JutsuKeys == 0 then return "CFG.JutsuKeys vazio" end
return nil
end,
start = function() Z.charging = nil end,
stop = function() Z.chargeStop() end,
step = function()
if Z.chargeStep() then Z.why("autojutsu", "recarregando chakra (tecla " .. tostring(CFG.ChargeKey) .. ")"); return end
local tgt = nearest(enemies(false), CFG.Range)
if not tgt then Z.why("autojutsu", "nenhum inimigo dentro de " .. CFG.Range .. " studs"); return end
Z.ensureGuide()
local now = os.clock()
Guide.force = tgt
if now - Z.lastFight > 10 or Mode.state() == "ready" then if Mode.press() then task.wait(0.3 + (math.random()-0.5)*0.18) end end
Z.lastFight = now
if now - (noteAt.jutsu or 0) < CFG.JutsuInterval then return end
noteAt.jutsu = now
local run = UG.run or function(_, f) f() end
run(tgt, function()
for _, k in ipairs(CFG.JutsuKeys) do Z.aimAt(tgt); tapKey(k); task.wait(0.15 + (math.random()-0.5)*0.09) end
Z.why("autojutsu", "usou jutsus em " .. tgt.Name)
end)
end }
local fly = {}
def { id = "fly", label = "Voar (WASD/Space/Ctrl)",
start = function()
local r = root(); if not r then return end
-- anti-detect: MaxForce reduzido para evitar picos de aceleração irrealistas
fly.bv = mkBV(nil, {}); fly.bv.MaxForce = V3one * (2.5e4 + math.random()*8e3); fly.bv.Parent = r
fly.bg = mkBG(nil, {}); local _ft = 2.5e4 + math.random()*8e3; fly.bg.MaxTorque = Vector3.new(_ft, _ft, _ft); fly.bg.P = 1800 + math.random()*800; fly.bg.D = 200 + math.random()*80; fly.bg.Parent = r
fly.bv.Velocity = V3zero
local _flyTTL = 180 + math.random(120)
task.delay(_flyTTL, function() pcall(function() if fly.bv and fly.bv.Parent then fly.bv:Destroy() end end) end)
task.delay(_flyTTL + math.random(30), function() pcall(function() if fly.bg and fly.bg.Parent then fly.bg:Destroy() end end) end)
local h0 = hum()
if h0 then fly.ps = h0.PlatformStand; h0.PlatformStand = true end
fly.c = RS.RenderStepped:Connect(function(dt)
local r2, cam = root(), Workspace.CurrentCamera
if not (r2 and fly.bv and fly.bv.Parent) then return end
if UIS:GetFocusedTextBox() then fly.bv.Velocity = V3zero; return end
local d = Vector3.zero
if UIS:IsKeyDown(Enum.KeyCode.W) then d += cam.CFrame.LookVector end
if UIS:IsKeyDown(Enum.KeyCode.S) then d -= cam.CFrame.LookVector end
if UIS:IsKeyDown(Enum.KeyCode.D) then d += cam.CFrame.RightVector end
if UIS:IsKeyDown(Enum.KeyCode.A) then d -= cam.CFrame.RightVector end
if UIS:IsKeyDown(Enum.KeyCode.Space) then d += Vector3.yAxis end
if UIS:IsKeyDown(Enum.KeyCode.LeftControl) then d -= Vector3.yAxis end
local spd = Core.flySlow and (CFG.SafeFlySpeed or 14) or CFG.FlySpeed
-- anti-detect: cap speed para ficar abaixo de thresholds comuns de AC (~50-60 studs/s)
spd = math.min(spd, Core.flySlow and 16 or 55)
local want = d.Magnitude > 0 and d.Unit * spd or Vector3.zero
-- smooth acceleration/deceleration curve (ease-in when starting, ease-out when stopping)
local accelRate = d.Magnitude > 0 and (Core.flySlow and 3 or 6) or 12 -- mais suave = mais natural
local k = 1 - math.exp(-accelRate * math.min(dt or 0.016, 0.1))
local t = os.clock()
-- anti-detect: multi-frequency drift mimicking natural wobble
local drift = Vector3.new(
math.sin(t*1.3)*0.4 + math.sin(t*3.7)*0.12,
math.sin(t*0.7)*0.15 + math.cos(t*2.1)*0.08,
math.cos(t*1.1)*0.4 + math.sin(t*4.3)*0.1
)
local jit = Vector3.new((math.random()-0.5)*0.6, (math.random()-0.5)*0.25, (math.random()-0.5)*0.6)
-- anti-detect: occasional altitude micro-correction
if not fly._altJit then fly._altJit = 0 end
fly._altJit = fly._altJit + dt
if fly._altJit > (2 + math.random() * 3) then
fly._altJit = 0
jit = jit + Vector3.new(0, (math.random()-0.5)*1.5, 0)
end
fly.bv.Velocity = fly.bv.Velocity:Lerp(want, k) + drift + jit
local look = cam.CFrame.LookVector
local flat = Vector3.new(look.X, 0, look.Z)
if flat.Magnitude > 0.01 then fly.bg.CFrame = CFrame.lookAt(r2.Position, r2.Position + flat) end
-- anti-detect: air time spoof — ground touch mais frequente (3-6s) e mais realista
if not fly._airT then fly._airT = os.clock() + 3 + math.random()*3 end
if os.clock() > fly._airT then
fly._airT = os.clock() + 3 + math.random()*3
task.spawn(function()
pcall(function()
local _r = root(); local _h = hum()
if _r and _h then
local _origV = fly.bv and fly.bv.Velocity
local _origPos = _r.Position
-- raycast para encontrar o chão
local _ray = Workspace:Raycast(_r.Position, Vector3.new(0,-500,0))
if _ray then
local _gPos = _ray.Position + Vector3.new(0, 3 + math.random()*0.5, 0)
-- descer suavemente em vez de teleportar (menos detectável)
_r.CFrame = CFrame.new(_gPos) * (_r.CFrame - _r.CFrame.Position)
-- ficar no chão tempo suficiente para registrar FloorMaterial != Air
task.wait(0.04 + math.random()*0.03)
-- voltar à posição original suavemente
_r.CFrame = CFrame.new(_origPos) * (_r.CFrame - _r.CFrame.Position)
if fly.bv and _origV then fly.bv.Velocity = _origV end
end
end
end)
end)
end
-- anti-detect: micro-variação na MaxForce a cada frame (evita padrão constante)
if math.random() < 0.05 then
pcall(function() fly.bv.MaxForce = V3one * (2.2e4 + math.random()*1e4) end)
end
end)
end,
stop = function()
if fly.c then fly.c:Disconnect() end
pcall(function() if fly.bv then fly.bv:Destroy() end end)
pcall(function() if fly.bg then fly.bg:Destroy() end end)
do local h1 = hum(); if h1 then h1.PlatformStand = fly.ps == true end end
fly = {}
Core.flySlow = false
local h, r = hum(), root()
if h and r and h.FloorMaterial == Enum.Material.Air then
local bv = mkBV(nil, {})
-- anti-detect: descer devagar para simular queda natural (não teleport)
bv.MaxForce = Vector3.new(0, 2e4 + math.random()*8e3, 0); bv.Velocity = Vector3.new(0, -18, 0); bv.Parent = r
task.spawn(function()
local t0 = os.clock()
while bv.Parent and os.clock() - t0 < 20 do
task.wait(0.1 + (math.random()-0.5)*0.06)
local h2 = hum()
if not h2 or h2.FloorMaterial ~= Enum.Material.Air then break end
end
pcall(function() bv:Destroy() end)
end)
end
end }
local esp = setmetatable({}, {__mode = "k"}) -- anti-detect: weak keys for GC cleanup
function Z.espClear()
for _, o in pairs(esp) do pcall(function() o.hl:Destroy(); o.bb:Destroy() end) end
esp = {}
end
def { id = "esp", label = "ESP players (+idade)", every = 0.22 + math.random() * 0.25, stop = Z.espClear, step = function()
local me = root()
for p, o in pairs(esp) do
if not p.Parent or not p.Character or o.char ~= p.Character then
pcall(function() o.hl:Destroy(); o.bb:Destroy() end); esp[p] = nil
end
end
for _, p in ipairs(Players:GetPlayers()) do
local c = p.Character
local _rc = c and root(c)
if p ~= LP and _rc and hum(c)
and (not me or (_rc.Position - me.Position).Magnitude <= CFG.ESPMaxDist) then
local o = esp[p]
if not o then
local ok2, res = pcall(function()
local host = espHost()
local _hl = Instance.new("Highlight")
_hl.Name = _rn[math.random(#_rn)] .. math.random(10,99)
_hl.FillTransparency = 0.65 + math.random() * 0.1; _hl.OutlineColor = Color3.new(1, 0, 0); _hl.Adornee = c
_hl.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
local ok3 = pcall(function() _hl.Parent = host end)
if not ok3 then _hl.Parent = c end
-- anti-detect: cycle highlights - destroy so they can be recreated with new name
task.delay(120 + math.random() * 90, function()
pcall(function() if _hl and _hl.Parent then _hl:Destroy() end end)
end)
local _bb = Instance.new("BillboardGui")
_bb.Name = _rn[math.random(#_rn)] .. math.random(10,99)
_bb.Size = UDim2.fromOffset(440, 110); _bb.AlwaysOnTop = true; _bb.LightInfluence = 0
_bb.StudsOffset = Vector3.new(0, 5.0, 0); _bb.Adornee = root(c); _bb.MaxDistance = CFG.ESPMaxDist or 1500
local ok4 = pcall(function() _bb.Parent = host end)
if not ok4 then _bb.Parent = root(c) end
local _tl = Instance.new("TextLabel")
_tl.Size = UDim2.new(1, 0, 0.26, 0); _tl.Position = UDim2.fromScale(0, 0)
_tl.BackgroundTransparency = 1; _tl.TextColor3 = Color3.fromRGB(255, 85, 85)
_tl.TextStrokeTransparency = 0; _tl.TextStrokeColor3 = Color3.fromRGB(0, 0, 0)
_tl.TextScaled = true; _tl.Font = Enum.Font.GothamBlack; _tl.Parent = _bb
local _tl2 = Instance.new("TextLabel")
_tl2.Size = UDim2.new(1, 0, 0.22, 0); _tl2.Position = UDim2.fromScale(0, 0.26)
_tl2.BackgroundTransparency = 1; _tl2.TextColor3 = Color3.fromRGB(220, 160, 160)
_tl2.TextStrokeTransparency = 0; _tl2.TextStrokeColor3 = Color3.fromRGB(0, 0, 0)
_tl2.TextScaled = true; _tl2.Font = Enum.Font.GothamBold; _tl2.Parent = _bb
local _tl3 = Instance.new("TextLabel")
_tl3.Size = UDim2.new(1, 0, 0.20, 0); _tl3.Position = UDim2.fromScale(0, 0.48)
_tl3.BackgroundTransparency = 1; _tl3.TextColor3 = Color3.fromRGB(255, 215, 80)
_tl3.TextStrokeTransparency = 0; _tl3.TextStrokeColor3 = Color3.fromRGB(0, 0, 0)
_tl3.TextScaled = true; _tl3.Font = Enum.Font.GothamBlack; _tl3.Parent = _bb
local _hpBg = Instance.new("Frame")
_hpBg.Name = "hb"; _hpBg.Size = UDim2.new(0.9, 0, 0, 7); _hpBg.Position = UDim2.new(0.05, 0, 0.74, 0)
_hpBg.BackgroundColor3 = Color3.fromRGB(30, 30, 30); _hpBg.BorderSizePixel = 0; _hpBg.Parent = _bb
Instance.new("UICorner", _hpBg).CornerRadius = UDim.new(0, 3)
local _hpF = Instance.new("Frame")
_hpF.Name = "f"; _hpF.Size = UDim2.fromScale(1, 1); _hpF.BackgroundColor3 = Color3.fromRGB(0, 220, 0)
_hpF.BorderSizePixel = 0; _hpF.Parent = _hpBg
Instance.new("UICorner", _hpF).CornerRadius = UDim.new(0, 3)
-- fundo semi-transparente para leitura fácil de longe
local _bgPanel = Instance.new("Frame")
_bgPanel.Name = _rn[math.random(#_rn)]; _bgPanel.Size = UDim2.new(1, 4, 0.72, 0); _bgPanel.Position = UDim2.new(0, -2, 0, 0)
_bgPanel.BackgroundColor3 = Color3.fromRGB(0, 0, 0); _bgPanel.BackgroundTransparency = 0.55
_bgPanel.BorderSizePixel = 0; _bgPanel.ZIndex = 0; _bgPanel.Parent = _bb
Instance.new("UICorner", _bgPanel).CornerRadius = UDim.new(0, 6)
return { hl = _hl, bb = _bb, tl = _tl, tl2 = _tl2, tl3 = _tl3, hpF = _hpF, char = c }
end)
if ok2 and res then o = res; esp[p] = o end
end
if o then
local h = hum(c)
local dist = me and _rc and math.floor((_rc.Position - me.Position).Magnitude) or 0
-- performance: skip text update for far players (>600 studs, update every 3rd cycle)
if dist > 600 then
if not o._skipC then o._skipC = 0 end
o._skipC = o._skipC + 1
if o._skipC % 3 ~= 0 then
-- destroy highlight se longe, recria no proximo ciclo completo
if dist > 900 and o.hl and o.hl.Parent then pcall(function() o.hl:Destroy() end); o.hl = nil end
local _newRoot = root(c)
if o.bb and _newRoot then o.bb.Adornee = _newRoot end
if o.hl and o.hl.Parent then o.hl.FillTransparency = 0.65 + 0.1 * math.sin(os.clock() * 2) end
continue
end
end
local ek, en = Core.playerEyeKind(p)
local hf = math.clamp(h.Health / math.max(h.MaxHealth, 1), 0, 1)
local ok2h, oh = pcall(HUD.overhead, p)
local vila = (ok2h and oh and oh.village) or "?"
local weapon = "Fists"
pcall(function() local t = c:FindFirstChildOfClass("Tool"); if t then weapon = t.Name end end)
local combat = h.Health < h.MaxHealth * 0.95
local combatTag = combat and " [COMBAT]" or ""
-- Line 1: Name [COMBAT]
o.tl.Text = p.Name .. combatTag
o.tl.TextColor3 = combat and Color3.fromRGB(255, 85, 85) or Color3.fromRGB(255, 180, 180)
-- Line 2: weapon · clan · HP · dist · age
local age = ""
pcall(function() age = Z.ageOf(p) end)
local ageTxt = age ~= "" and (" · " .. age) or ""
local line2 = weapon .. " · " .. vila .. " · " .. math.floor(h.Health) .. " HP · " .. dist .. "m" .. ageTxt
o.tl2.Text = line2
-- Line 3: Eye info
if ek then
local eyeLabel = Core.eyeLabel(ek, en)
o.tl3.Text = eyeLabel .. " · ON"
o.tl3.TextColor3 = Color3.fromRGB(255, 215, 80)
o.tl3.Visible = true
else
o.tl3.Text = ""
o.tl3.Visible = false
end
-- HP bar
o.hpF.Size = UDim2.fromScale(hf, 1)
o.hpF.BackgroundColor3 = Color3.fromRGB(0, math.floor(220 * hf), 0)
-- Highlight: destroy fora de 900 studs, recria dentro (libera slots)
if dist > 900 then
if o.hl and o.hl.Parent then pcall(function() o.hl:Destroy() end); o.hl = nil end
else
if not o.hl or not o.hl.Parent then
pcall(function()
local host = espHost()
local _hlR = Instance.new("Highlight")
_hlR.Name = _rn[math.random(#_rn)] .. math.random(10,99)
_hlR.FillTransparency = 0.65; _hlR.Adornee = c
_hlR.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
local ok3r = pcall(function() _hlR.Parent = host end)
if not ok3r then _hlR.Parent = c end
o.hl = _hlR
task.delay(120 + math.random() * 90, function()
pcall(function() if _hlR and _hlR.Parent then _hlR:Destroy() end end)
end)
end)
end
if o.hl then
-- anti-detect: pulsação com multi-frequência (menos previsível que sin simples)
local _t = os.clock()
o.hl.FillTransparency = 0.68 + 0.06 * math.sin(_t * 1.7) + 0.03 * math.cos(_t * 3.1)
local hlCol = ek and Core.eyeColor(ek, en) or Color3.fromHSV(hf * 0.33, 1, 1)
o.hl.FillColor = hlCol; o.hl.OutlineColor = hlCol
end
end
end
elseif esp[p] then
pcall(function() esp[p].hl:Destroy(); esp[p].bb:Destroy() end); esp[p] = nil
end
end
end }
def { id = "kill", label = "Auto kill", every = 0.25, stop = function() Z.hoverStop(); Z._killTarget = nil; Z._killTime = 0 end, step = function()
local t = Z.pickTarget(enemies(false), CFG.Range)
-- anti-detect: target rotation — switch after 4-7s to avoid aimbot pattern
if t and Z._killTarget == t and os.clock() - (Z._killTime or 0) > (4 + math.random() * 3) then
local alt = Z.pickTarget(enemies(false), CFG.Range, function(e) return e ~= t end)
if alt then t = alt end
Z._killTime = os.clock()
elseif t ~= Z._killTarget then
Z._killTarget = t; Z._killTime = os.clock()
end
if t and CFG.BossHover and Z.Boss.id(t) then Z.hoverTarget = t
elseif Z.hover or Z.hoverTarget then Z.hoverStop() end
if t then attack(t) else Z.why("kill", "nenhum inimigo dentro de " .. CFG.Range .. " studs") end
end }
def { id = "tpkill", label = "TP Kill (teleport + dash + aim)", every = 0.16 + math.random() * 0.1, stop = function() Z.hoverStop() end, step = function()
local me2 = root()
if not me2 then return end
local startPos = me2.CFrame
local maxRange = CFG.TPKillRange or 300
-- priorizar alvo: score = HP ratio + distância normalizada + bonus combate
local candidates = {}
for _, e in ipairs(enemies(false)) do
local er = root(e)
if er then
local d = (er.Position - me2.Position).Magnitude
if d > 5 and d < maxRange then
local eh = hum(e)
local hp = eh and eh.Health or 999999
local maxHp = eh and eh.MaxHealth or 999999
local hpRatio = hp / math.max(maxHp, 1)
-- score: menor = melhor. HP ratio pesa 60%, distância 40%
local inCombat = hp < maxHp * 0.95
local score = hpRatio * 0.6 + (d / maxRange) * 0.4 - (inCombat and 0.3 or 0)
candidates[#candidates + 1] = { m = e, d = d, hp = hp, score = score }
end
end
end
table.sort(candidates, function(a, b) return a.score < b.score end)
local best = candidates[1] and candidates[1].m or nil
if best then
local er = root(best)
if er then
-- se dash bug ativo, usar dash na direção do alvo primeiro
local dashOn = byId.dashbug and byId.dashbug.on
local dist = (er.Position - me2.Position).Magnitude
if dashOn and dist > 30 and dist < 150 then
-- dash na direção do inimigo (aproximação rápida sem teleport)
local dashDir = (er.Position - me2.Position).Unit
pcall(function() dashBug(dashDir, math.min(CFG.DashMult or 3.5, dist / 16)) end)
task.wait(0.15 + math.random() * 0.1)
me2 = root(); if not me2 then return end
er = root(best); if not er then return end
end
-- teleport com predição de velocidade do alvo
local vel = er.AssemblyLinearVelocity or Vector3.zero
local predTime = math.clamp(dist * 0.002, 0.05, 0.3)
local predictedPos = er.Position + vel * predTime
local behindDir = (me2.Position - predictedPos).Unit
local offset = behindDir * (3 + math.random() * 2)
local dest = predictedPos + offset
tpTo(CFrame.lookAt(dest, predictedPos))
task.wait(0.04 + math.random() * 0.04)
-- apontar câmera pro alvo (silent aim já redireciona no hook)
if CFG.AimOn and Guide.aim then
pcall(function()
local cam = Workspace.CurrentCamera
if cam then
local aimPos = er.Position + (er.AssemblyLinearVelocity or Vector3.zero) * (CFG.GuideLead or 0.1)
local want = CFrame.lookAt(cam.CFrame.Position, aimPos)
local t = 0.2 + math.random() * 0.15
cam.CFrame = cam.CFrame:Lerp(want, t * t * (3 - 2 * t))
end
end)
end
-- combo inteligente baseado no HP
local eh = hum(best)
local hpRatio = eh and (eh.Health / eh.MaxHealth) or 1
attack(best)
task.wait(0.03 + math.random() * 0.04)
attack(best)
if hpRatio < 0.5 then
task.wait(0.02 + math.random() * 0.03)
attack(best)
end
if hpRatio < 0.2 and math.random() < 0.8 then
task.wait(0.02 + math.random() * 0.02)
attack(best)
end
-- retorno inteligente
local returnChance = dist > 100 and 0.75 or (dist > 50 and 0.5 or 0.3)
local curRoot = root()
if math.random() < returnChance and curRoot and (startPos.Position - curRoot.Position).Magnitude > 15 then
task.wait(0.04 + math.random() * 0.06)
tpTo(startPos)
end
end
else
Z.why("tpkill", "nenhum NPC em " .. maxRange .. " studs")
end
end }
-- Dash Bug v2: exploita o dash do jogo para ir mais longe sem detecção
-- Funciona simulando input de dash com momentum multiplicado via BodyVelocity curto
-- v2: direcional (WASD), cooldown variável anti-detect, força escalonada
local _dashCool = 0
local _dashCount = 0
local function dashBug(dir, mult)
local r = root(); if not r then return end
local h = hum(); if not h or h.Health <= 0 then return end
local now = os.clock()
local coolBase = 0.3 + math.random() * 0.15
-- cooldown adaptativo: aumenta após muitos dashes seguidos (anti-detect)
local coolExtra = math.min(_dashCount * 0.05, 0.3)
if now - _dashCool < (coolBase + coolExtra) then return end
_dashCool = now
_dashCount = _dashCount + 1
-- reset contador se parou de usar por >2s
task.delay(2 + math.random(), function() if os.clock() - _dashCool > 2 then _dashCount = 0 end end)
dir = dir or r.CFrame.LookVector
mult = mult or 3.5
-- anti-detect: limitar mult para não exceder threshold de speed check (~80 studs/s)
mult = math.clamp(mult, 1.5, 4.5)
-- determinar tecla baseado na direção relativa à câmera
local cam = Workspace.CurrentCamera
local dashKey = Enum.KeyCode.W
pcall(function()
if cam then
local look = cam.CFrame.LookVector
local right = cam.CFrame.RightVector
local fwd = look:Dot(dir)
local side = right:Dot(dir)
if math.abs(side) > math.abs(fwd) then
dashKey = side > 0 and Enum.KeyCode.D or Enum.KeyCode.A
elseif fwd < 0 then
dashKey = Enum.KeyCode.S
end
end
end)
pcall(function()
local vim = game:GetService("VirtualInputManager")
-- anti-detect: timing variável imitando double-tap humano real
local tapHold = 0.012 + math.random()*0.018
local tapGap = 0.02 + math.random()*0.035
-- primeiro tap
vim:SendKeyEvent(true, dashKey, false, game)
task.wait(tapHold)
vim:SendKeyEvent(false, dashKey, false, game)
task.wait(tapGap)
-- segundo tap (ativa dash)
vim:SendKeyEvent(true, dashKey, false, game)
task.wait(0.008 + math.random()*0.012)
-- injeta momentum extra via BV com força proporcional + carry
local forceMult = mult * (0.9 + math.random() * 0.2)
-- carry: adicionar velocidade atual na mesma direção (momentum natural)
local curVel = r.AssemblyLinearVelocity or Vector3.zero
local carryMag = curVel.Magnitude > 0.1 and dir:Dot(curVel.Unit) * curVel.Magnitude * 0.15 or 0
local carryBonus = math.clamp(carryMag, 0, 8)
local bv = mkBV(r, {})
-- anti-detect: MaxForce reduzido para evitar picos irrealistas
bv.MaxForce = Vector3.new(3e4 + math.random()*1.5e4, 1.2e3, 3e4 + math.random()*1.5e4)
-- anti-detect: cap velocidade final em ~75 studs/s para ficar abaixo de speed checks
local rawSpeed = 16 * forceMult + carryBonus + math.random()*2
local cappedSpeed = math.min(rawSpeed, 75)
bv.Velocity = dir * cappedSpeed + Vector3.new(0, math.random()*1.2, 0)
-- duração proporcional à força (mais força = mais tempo, parece natural)
local bvDur = math.clamp(0.1 + forceMult * 0.02, 0.1, 0.22) + math.random() * 0.04
task.delay(bvDur, function()
pcall(function() bv:Destroy() end)
end)
task.wait(0.05 + math.random()*0.04)
vim:SendKeyEvent(false, dashKey, false, game)
end)
end
def { id = "dashbug", label = "Dash Bug (dash vai mais longe)", every = 0.3 + math.random() * 0.15,
step = function()
local r = root()
if not r then return end
local h = hum()
if not h or h.Health <= 0 or h.MoveDirection.Magnitude < 0.1 then return end
-- anti-detect: pausa aleatória a cada 5-9 dashes (simula jogador normal)
if not Z._dashBurst then Z._dashBurst = 0; Z._dashPause = 0 end
if os.clock() < Z._dashPause then return end
Z._dashBurst = Z._dashBurst + 1
if Z._dashBurst > (5 + math.random(4)) then
Z._dashBurst = 0
Z._dashPause = os.clock() + 0.8 + math.random() * 1.2
return
end
dashBug(h.MoveDirection.Unit, CFG.DashMult or 3.5)
end }
local cool = setmetatable({}, { __mode = "k" })
Z.farm = { got = {}, drops = setmetatable({}, { __mode = "k" }) }
Z.farm.ORDER = { "wood", "stone", "bone" }
Z.farm.KEY = { wood = "FarmWood", stone = "FarmStone", bone = "FarmBone" }
function Z.farm.live(id) local f = byId[id]; return f ~= nil and f.on == true end
function Z.farm.goalOf(kind) return tonumber(CFG[Z.farm.KEY[kind] or ""]) or 0 end
function Z.farm.hasWord(name, words)
local n = " " .. normName(name or "") .. " "
for _, w in ipairs(words or {}) do
local x = normName(w)
if x ~= "" and (string.find(n, " " .. x .. " ", 1, true) or (#x >= 5 and string.find(n, x, 1, true))) then return true end
end
return false
end
function Z.farm.isDrop(name, pats, no)
return Z.farm.hasWord(name, pats) and not Z.farm.hasWord(name, no)
end
function Z.farm.waitS(id, secs)
local t0 = os.clock()
while Z.farm.live(id) and os.clock() - t0 < secs do task.wait(0.2 + (math.random()-0.5)*0.12) end
end
function Z.farm.watch(pats, no, pos)
local w = { found = {}, names = {}, any = 0, pos = pos }
w.conn = Workspace.DescendantAdded:Connect(function(d)
if not (d:IsA("Tool") or d:IsA("Model") or d:IsA("ProximityPrompt") or d:IsA("BasePart")) then return end
task.delay(0.03, function()
local par = d.Parent
if not par or (LP.Character and d:IsDescendantOf(LP.Character)) then return end
if not (d:IsA("Tool") or d:IsA("ProximityPrompt") or par == Workspace or par:IsA("Folder")
or (d:IsA("Model") and not d:FindFirstChildOfClass("Humanoid"))) then return end
local part = Z.partFor(d)
if w.pos and part and (part.Position - w.pos).Magnitude > 45 then return end
Z.farm.drops[d] = os.clock()
local nm = d:IsA("ProximityPrompt") and ((d.ObjectText or "") .. " " .. par.Name) or d.Name
w.any += 1
if #w.names < 10 and not table.find(w.names, nm) then w.names[#w.names + 1] = nm end
if Z.farm.isDrop(nm, pats, no) then w.found[#w.found + 1] = d end
end)
end)
return w
end
function Z.farm.unwatch(w) if w and w.conn then w.conn:Disconnect(); w.conn = nil end end
function Z.farm.grab(d)
local r, h, part = root(), hum(), Z.partFor(d)
if not (r and part) then return false end
if h and (part.Position - r.Position).Magnitude > 8 then
h:MoveTo(part.Position)
local t0 = os.clock()
while os.clock() - t0 < 4 and d:IsDescendantOf(Workspace) and (part.Position - r.Position).Magnitude > 7 do task.wait(0.1 + (math.random()-0.5)*0.06) end
end
if not d:IsDescendantOf(Workspace) then return true end
if firetouchinterest then task.wait(math.random() * 0.05); pcall(function() firetouchinterest(r, part, 0); firetouchinterest(r, part, 1) end) end
local pr = d:IsA("ProximityPrompt") and d or d:FindFirstChildWhichIsA("ProximityPrompt", true) or d:FindFirstChildWhichIsA("ClickDetector", true)
if pr then task.wait(0.1 + (math.random()-0.5)*0.06); act(pr) end
local t0 = os.clock()
while os.clock() - t0 < 1.5 and d:IsDescendantOf(Workspace) do task.wait(0.1 + (math.random()-0.5)*0.06) end
return not d:IsDescendantOf(Workspace)
end
function Z.farm.stand(pos, off)
local r = root()
local dir = r and Vector3.new(r.Position.X - pos.X, 0, r.Position.Z - pos.Z) or Vector3.new(1, 0, 0)
if dir.Magnitude < 1 then dir = Vector3.new(1, 0, 0) end
local p = pos + dir.Unit * (off or 4)
local params = RaycastParams.new()
params.FilterDescendantsInstances = { LP.Character }
params.FilterType = Enum.RaycastFilterType.Exclude
local hit = Workspace:Raycast(Vector3.new(p.X, pos.Y + 6, p.Z), Vector3.new(0, -120, 0), params)
return CFrame.new(p.X, (hit and hit.Position.Y or pos.Y) + 3, p.Z)
end
function Z.farm.posRad(n)
if n:IsA("ProximityPrompt") or n:IsA("ClickDetector") then
local cf = posOf(n); return cf and cf.Position, 0
end
local pos, rad = nil, 3
pcall(function()
if n:IsA("Model") then
local cf, sz = n:GetBoundingBox(); pos, rad = cf.Position, math.max(sz.X, sz.Z) / 2
elseif n:IsA("BasePart") then
pos, rad = n.Position, math.max(n.Size.X, n.Size.Z) / 2
end
end)
return pos, math.min(rad, 25)
end
function Z.farm.models(kind)
Z.farm.mc = Z.farm.mc or {}
local c = Z.farm.mc[kind]
if c and os.clock() - c.at < 5 then return c.list end
local words = (kind == "wood") and CFG.NodeWood or CFG.NodeStone
local rej = (kind == "wood") and CFG.DropStick or CFG.DropRock
local list = {}
for _, d in ipairs(Workspace:GetDescendants()) do
if (d:IsA("Model") or d:IsA("BasePart")) and #list < 400 and Z.farm.hasWord(d.Name, words) and not Z.farm.hasWord(d.Name, rej)
and not d:FindFirstAncestorWhichIsA("Tool") and not d:FindFirstChildOfClass("Humanoid") then
local par = d.Parent
local ok = not (par and par:IsA("Model") and Z.farm.hasWord(par.Name, words))
if ok and not (par and par:IsA("Model") and par:FindFirstChildOfClass("Humanoid")) then list[#list + 1] = d end
end
end
Z.farm.mc[kind] = { at = os.clock(), list = list }
return list
end
function Z.farm.node(kind)
local r = root(); if not r then return nil end
local rej = (kind == "wood") and CFG.DropStick or CFG.DropRock
local best, bd
local now = os.clock()
for _, m in ipairs(Z.farm.models(kind)) do
if m.Parent and not Z.stuckSkip(m) and now - (cool[m] or 0) > CFG.FarmCooldown and (now - (Z.farm.drops[m] or -1e9)) > 120 then
local pos = Z.farm.posRad(m)
if pos then
local d = (pos - r.Position).Magnitude
if not bd or d < bd then best, bd = m, d end
end
end
end
if best then return best end
bd = nil
local bs
for _, e in ipairs(interactables()) do
local i = e.inst
if i.Parent and not Z.stuckSkip(i) and now - (cool[i] or 0) > CFG.FarmCooldown
and not (i:IsA("ProximityPrompt") and not i.Enabled) and not i:FindFirstAncestorWhichIsA("Tool") then
local fresh, a = false, i
for _ = 1, 4 do
if a and (now - (Z.farm.drops[a] or -1e9)) < 120 then fresh = true; break end
a = a and a.Parent
end
if not fresh and not Z.farm.hasWord(e.label, rej)
and not (kind == "wood" and Z.farm.hasWord(e.label, CFG.DropStickNo) and not Z.farm.hasWord(e.label, { "tree", "arvore" })) then
local sc = smartScore(e.label, CFG.Resources[kind])
if sc >= CFG.FuzzyMin then
local cf = posOf(i)
if cf then
local d = (cf.Position - r.Position).Magnitude
if isBetter(sc, d, bs, bd) then best, bs, bd = i, sc, d end
end
end
end
end
end
return best
end
function Z.farm.hit(node, id, w)
local t0 = os.clock()
while Z.farm.live(id) and os.clock() - t0 < (CFG.FarmHitMax or 25) do
if not node:IsDescendantOf(Workspace) or (node:IsA("ProximityPrompt") and not node.Enabled) or #w.found > 0 then return true end
if node:IsA("ProximityPrompt") or node:IsA("ClickDetector") then act(node)
else
local r, pos = root(), Z.farm.posRad(node)
if r and pos then
pcall(function() r.CFrame = CFrame.lookAt(r.Position, Vector3.new(pos.X, r.Position.Y, pos.Z)) end)
local cam = Workspace.CurrentCamera
if cam then pcall(function() cam.CFrame = CFrame.lookAt(cam.CFrame.Position, pos) end) end
end
Z.clickM1()
end
task.wait(0.3 + (math.random()-0.5)*0.18)
end
return not node:IsDescendantOf(Workspace) or #w.found > 0 or w.any > 0
end
function Z.farm.cycle(kind, id)
local goal = Z.farm.goalOf(kind)
if goal > 0 and (Z.farm.got[kind] or 0) >= goal then return true end
local pats = (kind == "wood") and CFG.DropStick or CFG.DropRock
local no = (kind == "wood") and CFG.DropStickNo or CFG.DropRockNo
local node = Z.farm.node(kind)
if not node then
Z.why(id, "0 alvos (ajuste CFG.Resources." .. kind .. ")")
if os.clock() - (noteAt[kind] or 0) > 10 then noteAt[kind] = os.clock(); note("farm " .. kind .. ": 0 alvos (ajuste CFG.Resources." .. kind .. ")") end
Z.farm.waitS(id, 1)
return false
end
local npos, rad = Z.farm.posRad(node)
if not npos then cool[node] = os.clock(); return false end
local cf = { Position = npos }
local function near()
local r = root()
if not r then return false end
if node:IsA("ProximityPrompt") or node:IsA("ClickDetector") then return Z.inReach(node, npos) end
return Vector3.new(r.Position.X - npos.X, 0, r.Position.Z - npos.Z).Magnitude <= rad + 5 and math.abs(r.Position.Y - npos.Y) < 30
end
Z.why(id, string.format("alvo: %s (%d studs)", node.Name, math.floor((npos - root().Position).Magnitude)))
if not near() then tpTo(Z.farm.stand(npos, rad + 3)) end
if not near() then
local h = hum(); if h then h:MoveTo(npos) end
local t0 = os.clock()
while Z.farm.live(id) and os.clock() - t0 < 5 and not near() do task.wait(0.15 + (math.random()-0.5)*0.09) end
end
local w = Z.farm.watch(pats, no, cf.Position)
local broken = Z.farm.hit(node, id, w)
local t0 = os.clock()
while Z.farm.live(id) and #w.found == 0 and os.clock() - t0 < 4 do task.wait(0.2 + (math.random()-0.5)*0.12) end
task.wait(0.4 + math.random() * 0.2)
Z.farm.unwatch(w)
local seen, got = {}, 0
for _, d in ipairs(w.found) do
local key = Z.partFor(d) or d
if not seen[key] and got < 3 and Z.farm.live(id) then
seen[key] = true
if Z.farm.grab(d) then got += 1 end
end
end
if got == 0 and Z.farm.live(id) then
for _, d in ipairs(toolDrops()) do
if d.Parent and not d.Parent:FindFirstChildOfClass("Humanoid") and Z.farm.isDrop(d.Name, pats, no) then
local hp = d:FindFirstChild("Handle") or d:FindFirstChildWhichIsA("BasePart")
if hp and (hp.Position - cf.Position).Magnitude <= 30 and Z.farm.grab(d) then got += 1; break end
end
end
end
cool[node] = os.clock()
if got > 0 then
Z.farm.got[kind] = (Z.farm.got[kind] or 0) + got
Z.why(id, string.format("pegou %d (total %d%s)", got, Z.farm.got[kind], goal > 0 and ("/" .. goal) or ""))
else
Z.stuckHit(node, broken and 3 or 1, broken and 60 or 300, "farm " .. kind)
Z.why(id, (broken and "quebrou" or "nao quebrou em " .. tostring(CFG.FarmHitMax) .. "s (" .. node.Name .. ")") .. " mas nao pegou o drop certo; apareceu: "
.. (#w.names > 0 and table.concat(w.names, ", ") or "nada novo") .. " (ajuste os nomes dos drops na aba Farm)")
end
if goal > 0 and (Z.farm.got[kind] or 0) >= goal then return true end
Z.farm.waitS(id, CFG.FarmWait or 3)
return false
end
function Z.farm.findBtn(words, min)
local best, bs
for _, l in ipairs(HUD.labels()) do
if HUD.shown(l) then
local t = HUD.clean(l.Text)
if t ~= "" and #t < 40 then
local sc = smartScore(t, words)
if sc >= min then
local b = l:IsA("TextButton") and l or l:FindFirstAncestorWhichIsA("GuiButton")
if b and (not bs or sc > bs) then best, bs = b, sc end
end
end
end
end
return best
end
function Z.farm.jobBtn()
for _, l in ipairs(HUD.labels()) do
if l:IsA("TextLabel") and HUD.shown(l) then
local t = HUD.clean(l.Text)
if #t < 40 and Z.farm.hasWord(t, CFG.HunterWords) then
local row = l.Parent
for _ = 1, 5 do
if not row then break end
local found, n = nil, 0
for _, d in ipairs(row:GetDescendants()) do
if d:IsA("TextButton") and HUD.shown(d) then
local nn = normName(HUD.clean(d.Text))
if nn == "entrar" or nn == "enter" or nn == "escolher" or nn == "selecionar" or nn == "select" then found = d; n += 1 end
end
end
if n == 1 then return found end
if n > 1 then return nil end
row = row.Parent
end
end
end
end
return nil
end
function Z.farm.closeBtn()
local set = {}
for _, w in ipairs(CFG.CloseWords) do set[normName(w)] = true end
local pg = LP:FindFirstChildOfClass("PlayerGui"); if not pg then return nil end
local best
for _, sg in ipairs(pg:GetChildren()) do
if sg:IsA("ScreenGui") and sg.Enabled and sg ~= gui then
for _, d in ipairs(sg:GetDescendants()) do
if d:IsA("GuiButton") and HUD.shown(d) then
local t = d:IsA("TextButton") and normName(HUD.clean(d.Text)) or ""
if set[t] or set[normName(d.Name)] then
if not best or d.AbsoluteSize.X * d.AbsoluteSize.Y < best.AbsoluteSize.X * best.AbsoluteSize.Y then best = d end
end
end
end
end
end
return best
end
function Z.farm.jobStation()
local p = CFG.JobStationPos
if type(p) == "table" and p.x and p.y and p.z then
local pos, best, bd = Vector3.new(p.x, p.y, p.z), nil, nil
for _, e in ipairs(interactables()) do
local cf = e.inst.Parent and posOf(e.inst)
if cf then
local d = (cf.Position - pos).Magnitude
if d <= 25 and (not bd or d < bd) then best, bd = e.inst, d end
end
end
return CFrame.new(pos), best
end
local r = root(); if not r then return nil end
local best, bs, bd, bcf
for _, e in ipairs(interactables()) do
if e.inst.Parent then
local sc = smartScore(e.label, CFG.JobStationWords)
if sc >= CFG.FuzzyMin then
local cf = posOf(e.inst)
if cf then
local d = (cf.Position - r.Position).Magnitude
if isBetter(sc, d, bs, bd) then best, bs, bd, bcf = e.inst, sc, d, cf end
end
end
end
end
if best then return bcf, best end
for _, d in ipairs(Workspace:GetDescendants()) do
if (d:IsA("Model") or d:IsA("BasePart")) and not Players:GetPlayerFromCharacter(d) and Z.farm.hasWord(d.Name, CFG.JobStationWords) then
local part = Z.partFor(d)
if part then
local sc = smartScore(d.Name, CFG.JobStationWords)
local dist = (part.Position - r.Position).Magnitude
if isBetter(sc, dist, bs, bd) then bs, bd, bcf = sc, dist, part.CFrame; best = d:FindFirstChildWhichIsA("ProximityPrompt", true) or d:FindFirstChildWhichIsA("ClickDetector", true) end
end
end
end
return bcf, best
end
function Z.farm.isHunter()
local cur = Job.current()
return cur ~= nil and smartScore(cur, CFG.HunterWords) >= CFG.FuzzyMin
end
function Z.farm.ensureHunter(id)
if Z.farm.jobDone then return true end
Z.farm.jobDone = true
if Z.farm.isHunter() then return true end
local cf, inst = Z.farm.jobStation()
if not cf then
Z.why(id, "nao achei o lugar de trocar de trabalho: fique nele e use 'Gravar lugar do trabalho' na aba Farm")
note("farm osso: lugar de trocar de trabalho nao achado (grave na aba Farm)")
return false
end
tpTo(Z.farm.stand(cf.Position))
task.wait(0.4 + (math.random()-0.5)*0.24)
if inst and inst.Parent then act(inst) end
local picked = false
for i = 1, 14 do
task.wait(0.4 + (math.random()-0.5)*0.24)
local b = Z.farm.jobBtn()
if b then
Spawn.click(b, i > 7); picked = true
task.wait(0.5 + math.random() * 0.2)
local c = Z.farm.findBtn({ "confirmar", "confirm", "ok", "sim", "yes", "selecionar", "select", "escolher", "aceitar", "accept" }, 0.9)
if c then Spawn.click(c, i > 7); task.wait(0.4 + math.random() * 0.2) end
break
end
end
local cl = Z.farm.closeBtn()
if cl then Spawn.click(cl, true) end
task.wait(0.4 + math.random() * 0.2)
if not picked then
Z.why(id, "abri o lugar de trabalho mas nao vi o botao de cacador (nomes: " .. table.concat(CFG.HunterWords, ", ") .. ")")
return false
end
local ok = Z.farm.isHunter()
Z.why(id, ok and "trabalho: cacador confirmado" or "cliquei em cacador (nao consegui confirmar pela leitura do trabalho)")
return true
end
function Z.farm.cow()
local r = root(); if not r then return nil end
if os.clock() - (Z.farm.cowAt or 0) > 3 then
Z.farm.cowAt = os.clock(); Z.farm.cows = {}
local strict, loose = {}, {}
for _, d in ipairs(Workspace:GetDescendants()) do
if d:IsA("Humanoid") then
local m = d.Parent
if m and m:IsA("Model") and not Players:GetPlayerFromCharacter(m) then
if Z.farm.hasWord(m.Name, CFG.CowNames) or Z.farm.hasWord(d.DisplayName, CFG.CowNames) then strict[#strict + 1] = m
elseif CFG.AutoRelax and matchAny(m.Name, CFG.CowNames) then loose[#loose + 1] = m end
end
end
end
Z.farm.cows = (#strict > 0) and strict or loose
end
local best, bd
for _, m in ipairs(Z.farm.cows or {}) do
if m.Parent and alive(m) and root(m) then
local d = (root(m).Position - r.Position).Magnitude
if not bd or d < bd then best, bd = m, d end
end
end
return best
end
function Z.farm.boneCycle(id)
local goal = Z.farm.goalOf("bone")
if goal > 0 and (Z.farm.got.bone or 0) >= goal then return true end
Z.farm.ensureHunter(id)
local cow = Z.farm.cow()
if not cow then
Z.why(id, "nenhuma vaca encontrada (nomes: " .. table.concat(CFG.CowNames, ", ") .. ")")
Z.farm.cowAt = 0; Z.farm.waitS(id, 1.5)
return false
end
local cowR = root(cow); if not cowR then return false end
local w = Z.farm.watch(CFG.DropBone, {}, cowR.Position)
local t0 = os.clock()
while Z.farm.live(id) and cow.Parent and alive(cow) and root(cow) and os.clock() - t0 < 60 do
attack(cow)
if CFG.JutsuSpam and #CFG.JutsuKeys > 0 and not Z.chargeStep() then
for _, k in ipairs(CFG.JutsuKeys) do Z.ensureGuide(); Z.aimAt(cow); tapKey(k); task.wait(0.08 + (math.random()-0.5)*0.048) end
end
task.wait(0.15 + (math.random()-0.5)*0.09)
end
Z.chargeStop()
local died = not (cow.Parent and alive(cow))
task.wait(0.7 + math.random() * 0.3)
Z.farm.unwatch(w)
if not died then
Z.why(id, "a vaca nao morreu em 60s (golpe/jutsu nao acerta?)")
return false
end
local seen, picked = {}, 0
for _, d in ipairs(w.found) do
local key = Z.partFor(d) or d
if not seen[key] and picked < 3 and Z.farm.live(id) then
seen[key] = true
if Z.farm.grab(d) then picked += 1 end
end
end
Z.farm.got.bone = (Z.farm.got.bone or 0) + 1
Z.why(id, string.format("vaca morta (total %d%s), ossos pegos: %d%s", Z.farm.got.bone, goal > 0 and ("/" .. goal) or "", picked,
(picked == 0 and #w.names > 0) and (" | apareceu: " .. table.concat(w.names, ", ")) or ""))
if goal > 0 and Z.farm.got.bone >= goal then return true end
Z.farm.waitS(id, CFG.FarmWait or 3)
return false
end
function Z.farm.finish(kind, fid)
note(string.format("farm %s: meta de %d atingida", kind, Z.farm.goalOf(kind)))
byId[fid].request_off = true
for _, k in ipairs(Z.farm.ORDER) do
local nf = byId["farm_" .. k]
if k ~= kind and nf and not nf.on and Z.farm.goalOf(k) > 0 and (Z.farm.got[k] or 0) < Z.farm.goalOf(k) then
note("farm: proximo pedido -> " .. k)
task.delay(0, function() setFeature(nf, true) end)
return
end
end
end
for _, kind in ipairs({ "wood", "stone", "bone", "rope", "cloth" }) do
local fid = "farm_" .. kind
local planned = Z.farm.KEY[kind] ~= nil
def { id = fid, label = "Auto farm " .. kind, every = planned and 0.3 or 0.5,
start = function()
Z.farmTpDone = false
if planned then Z.farm.got[kind] = 0; Z.farm.jobDone = nil end
end,
step = function()
if planned then
if not (alive(LP.Character) and root()) then Z.why(fid, "personagem morto/sem corpo: esperando nascer"); return end
local done
if kind == "bone" then done = Z.farm.boneCycle(fid) else done = Z.farm.cycle(kind, fid) end
if done then Z.farm.finish(kind, fid) end
return
end
local r = root(); if not r then return end
local best, bs, bd
local group = {}
for _, e in ipairs(interactables()) do
if e.inst.Parent and not Z.stuckSkip(e.inst) and os.clock() - (cool[e.inst] or 0) > CFG.FarmCooldown then
local sc = smartScore(e.label, CFG.Resources[kind])
if sc >= CFG.FuzzyMin then
local cf = posOf(e.inst)
if cf then
group[#group + 1] = { e = e, cf = cf }
local d = (cf.Position - r.Position).Magnitude
if isBetter(sc, d, bs, bd) then best, bs, bd = e, sc, d end
end
end
end
end
if not best then
if os.clock() - (noteAt[kind] or 0) > 10 then
noteAt[kind] = os.clock()
note("farm " .. kind .. ": 0 alvos (ajuste CFG.Resources." .. kind .. ")")
end
return
end
local bcf = posOf(best.inst)
if bcf and not Z.inReach(best.inst, bcf.Position) then
if not Z.farmTpDone then
Z.farmTpDone = true; tpTo(bcf + Vector3.new(0, 3, 0))
else
local hh = hum(); if hh then hh:MoveTo(bcf.Position) end
Z.why("farm_" .. kind, "andando ate o recurso (so 1 teleporte por farm)"); return
end
end
task.wait(0.15 + (math.random()-0.5)*0.09); act(best.inst)
cool[best.inst] = os.clock()
Z.stuckHit(best.inst, 8, 30, "farm " .. kind)
local rr, n = root(), 0
for _, g in ipairs(group) do
if rr and g.e ~= best and n < 6 and g.e.inst.Parent and Z.inReach(g.e.inst, g.cf.Position) then
act(g.e.inst); cool[g.e.inst] = os.clock(); n += 1; task.wait(0.1 + (math.random()-0.5)*0.06)
end
end
end }
end
function Z.pvpAccept()
local pats = {}
for _, p in ipairs(CFG.PvpLoot) do pats[#pats + 1] = p end
for _, p in ipairs(CFG.ArmorHigher) do pats[#pats + 1] = p end
return pats
end
def { id = "pvp", label = "Auto farm PvP (loot)", every = 0.25, step = function()
local loot = Z.nearestLoot(Z.pvpAccept())
if loot then pickup(loot); Z.stuckHit(loot, 5, 60, "loot pvp"); return end
local t = Z.pickTarget(enemies(true), CFG.PvpRange)
if t then attack(t) end
end }
def { id = "boss", label = "Auto espadas de boss", every = 0.25, stop = function() Z.hoverStop() end, step = function()
local dropPats, bossPats = {}, {}
for _, b in pairs(CFG.BossTargets) do
if b.on then
for _, x in ipairs(b.drop) do dropPats[#dropPats + 1] = x end
for _, x in ipairs(b.boss) do bossPats[#bossPats + 1] = x end
end
end
local loot = Z.nearestLoot(dropPats)
if loot then Z.hoverStop(); pickup(loot); Z.stuckHit(loot, 5, 60, "loot boss"); return end
local t = nearest(enemies(false), 1e5, function(m)
if matchAny(m.Name, bossPats) then return true end
local k = Z.Boss.id(m)
local bt = k and CFG.BossTargets[k]
return bt ~= nil and bt.on
end)
if t then
Z.hoverTarget = CFG.BossHover and t or nil
if not CFG.BossHover then Z.hoverStop() end
attack(t); Z.why("boss", "atacando " .. t.Name .. (CFG.BossHover and " (de cima)" or ""))
else
Z.hoverStop()
if os.clock() - (noteAt.boss or 0) > 10 then
Z.why("boss", "nenhum boss casou com os nomes")
noteAt.boss = os.clock(); note("boss: nenhum boss casou (ajuste CFG.BossTargets)")
end
end
end }
Z.MADARA = { "madara" }
local bag = {}
do
function Z.hasBag()
for _, c in ipairs({ LP.Backpack, LP.Character }) do
if c then
for _, t in ipairs(c:GetChildren()) do
if t:IsA("Tool") and matchAny(t.Name, CFG.EyeBagPattern) then return true end
end
end
end
return false
end
hasBagNow = Z.hasBag
local bagTries, bagAt, bagWarned = 0, 0, false
Z.CRAFT_P = { "craft", "crafting", "fabricar", "bancada", "workbench", "forja", "forge" }
function Z.ensureBag()
if Z.hasBag() then bagTries = 0; return true end
local craft = CFG.EyeBagCraft
if not craft and bag.r then craft = function() bag.r:FireServer(table.unpack(bag.args, 1, bag.args.n)) end end
if not craft then
local station
if bagTries < 3 and os.clock() - bagAt >= 8 then
local r, bd = root(), nil
for _, e in ipairs(interactables()) do
local cf = r and e.inst.Parent and posOf(e.inst)
if cf and (smartScore(e.label, Z.CRAFT_P) >= 0.9 or smartScore(e.inst.Parent.Name, Z.CRAFT_P) >= 0.9) then
local d = (cf.Position - r.Position).Magnitude
if not bd or d < bd then station, bd = e.inst, d end
end
end
end
if station then
bagAt = os.clock(); bagTries += 1
note("sem craft gravado: tentando a bancada mais perto (" .. bagTries .. "/3)")
pickup(station); return false
end
if not bagWarned then bagWarned = true; note("bolsa de olhos nao detectada e sem craft/bancada: fabrique a mao ou grave o craft") end
return true
end
if bagTries >= 3 then return true end
if os.clock() - bagAt >= 3 then
bagAt = os.clock(); bagTries += 1
note("fabricando bolsa de olhos (" .. bagTries .. "/3)")
pcall(craft)
end
return false
end
end
function Core.eyeGo(inst)
local part = Z.partFor(inst); local r = root()
if not (part and r) then return end
local isPrompt = inst:IsA("ProximityPrompt")
local reach = isPrompt and inst.MaxActivationDistance or 10
if (part.Position - r.Position).Magnitude > math.max(reach - 2, 4) then
tpTo(part.CFrame + Vector3.new(0, 3, 0)); task.wait(0.3 + (math.random()-0.5)*0.18)
r = root(); if not r then return end
end
local mode = CFG.EyePick or "key"
if mode == "wait" then return end
if isPrompt then
if (part.Position - r.Position).Magnitude > reach + 2 then return end
if mode == "key" then
local key = inst.KeyboardKeyCode
if key == Enum.KeyCode.Unknown then key = Enum.KeyCode.E end
local vim = _VIM
pcall(function() vim:SendKeyEvent(true, key, false, game) end)
task.wait(math.max(inst.HoldDuration, 0.1) + 0.15 + math.random() * 0.2)
pcall(function() vim:SendKeyEvent(false, key, false, game) end)
else act(inst) end
elseif inst:IsA("Tool") then pickup(inst)
else act(inst) end
end
def { id = "eyes", label = "Auto get olhos (prioridade)", every = 0.3, step = function()
if not Z.ensureBag() then return end
local drop, dr, dd = Z.bestEye()
local pl, pr, pd
local r = root()
if CFG.EyeOf and r then
for _, p in ipairs(Players:GetPlayers()) do
if p ~= LP and alive(p.Character) and root(p.Character) and not CFG.Ignore[p.Name] then
local ok, nm = pcall(CFG.EyeOf, p)
if ok and nm then
local _, _, rk = Z.eyeStatus(tostring(nm))
if rk then
local pcr = root(p.Character)
if pcr then
local d = (pcr.Position - r.Position).Magnitude
if not pr or rk < pr or (rk == pr and d < pd) then pl, pr, pd = p.Character, rk, d end
end
end
end
end
end
end
if pl and (not dr or pr < dr or (pr == dr and pd < dd)) then attack(pl); return end
if drop then
local f = eyeFail[drop] or { n = 0 }
eyeFail[drop] = f
if (CFG.EyePick or "key") == "wait" then
f.w = f.w or os.clock()
Core.eyeGo(drop)
if os.clock() - f.w > 60 and drop.Parent then f.w = nil; f.skip = os.clock() + 90; note("olho: ninguem pegou em 60s; pulo por 90s") end
return
end
Core.eyeGo(drop); f.n += 1
if f.n >= 4 and drop.Parent then
f.n = 0; f.skip = os.clock() + 90
note("olho: nao consegui pegar (" .. tostring(drop.Name) .. "); pulo por 90s")
end
return
end
if CFG.EyesFromMadara then
local t = nearest(enemies(false), 1e5, function(m) return matchAny(m.Name, Z.MADARA) end)
if t then attack(t) end
end
end }
do
local RANKN = { "Rinnegan", "Mangekyo Eterno", "Mangekyo" }
local function strRank(str)
if type(str) ~= "string" or #str > 80 then return nil end
local ok, _, rk = Z.eyeStatus(str)
if ok and rk and rk <= 3 then return rk end
return nil
end
local function playerEye(p)
if CFG.EyeOf then
local ok, nm = pcall(CFG.EyeOf, p)
if ok and nm then return strRank(tostring(nm)), tostring(nm) end
return nil
end
local best, bn
local function chk(x) local rk = strRank(x); if rk and (not best or rk < best) then best, bn = rk, x end end
for _, o in ipairs({ p, p.Character }) do
if o then
for k, v in pairs(o:GetAttributes()) do chk(k); if type(v) == "string" then chk(v) end end
local n = 0
for _, d in ipairs(o:GetDescendants()) do
n += 1; if n > 400 then break end
if d:IsA("StringValue") then chk(d.Name); chk(d.Value)
elseif d:IsA("Tool") or d:IsA("Accessory") or d:IsA("Model") then chk(d.Name)
elseif d:IsA("TextLabel") then chk(d.Text) end
end
end
end
return best, bn
end
Smart.eyeRank = function(m)
local p = Players:GetPlayerFromCharacter(m)
if not p then return nil end
Smart.ec = Smart.ec or {}
local e = Smart.ec[p]
if e and os.clock() - e.t < 3 then return e.rk end
local ok, rk = pcall(playerEye, p)
rk = ok and rk or nil
Smart.ec[p] = { t = os.clock(), rk = rk }
return rk
end
local function scanTargets()
local out, r = {}, root()
for _, p in ipairs(Players:GetPlayers()) do
if p ~= LP and not CFG.Ignore[p.Name] then
local rk, nm = playerEye(p)
if rk then
local pr = root(p.Character)
out[#out + 1] = { p = p, rank = rk, name = nm, dist = (r and pr) and (pr.Position - r.Position).Magnitude or 1e9 }
end
end
end
for _, t in ipairs(out) do
local pr = root(t.p.Character)
t.cost = t.dist + (pr and Smart.crowd(t.p.Character, pr.Position) or 0) * 40
end
table.sort(out, function(a, b) if a.rank ~= b.rank then return a.rank < b.rank end return a.cost < b.cost end)
return out
end
local hunt, huntSkip, alerted, scanAt = { state = "idle" }, {}, {}, 0
local huntAsk = { ok = {}, ask = {} }
local function setKey(name, down)
local ok, code = pcall(function() return Enum.KeyCode[Z.DIGITS[name] or string.upper(name)] end)
if ok and code then pcall(function() _VIM:SendKeyEvent(down, code, false, game) end) end
end
local function chakraFrac()
local ok, c, m = pcall(CFG.ChakraReader or HUD.chakraReader)
if not ok or type(c) ~= "number" then return nil end
if type(m) == "number" and m > 0 then hunt.cmax = m else hunt.cmax = math.max(hunt.cmax or 0, c) end
return (hunt.cmax or 0) > 0 and c / hunt.cmax or nil
end
local function stopCharge()
if hunt.charging and CFG.ChargeKey then setKey(CFG.ChargeKey, false) end
hunt.charging = nil; hunt.rech = nil
end
local function huntEnd(msg)
stopCharge()
local prev = hunt.prevJob
if prev and CFG.AutoJob then
local cur = Job.current()
if cur and not Job.same(cur, prev) then task.spawn(function() Job.switch(prev) end) end
end
hunt = { state = "idle" }; huntBusy = false
eyeAlertHook(nil)
if msg then note(msg) end
end
local function begin(t, now)
local prev = Job.current()
hunt = { state = "bag", p = t.p, rank = t.rank, t0 = now, bagT = now, prevJob = prev }
huntBusy = true
pcall(Job.ensure, "hunt")
eyeAlertHook("CACANDO " .. t.p.Name .. " (" .. RANKN[t.rank] .. ")", 90)
end
local eyew = def { id = "eyewatch", label = "Aviso/caca: player com Rinnegan ou Mangekyo", every = 0.3,
stop = function() if hunt.state ~= "idle" then huntEnd() end; eyeAlertHook(nil) end,
step = function()
local now = os.clock()
if hunt.state == "idle" then
if now - scanAt < 1.5 then return end
scanAt = now
local list = scanTargets()
for p in pairs(alerted) do if not p.Parent then alerted[p] = nil end end
for _, t in ipairs(list) do
if alerted[t.p] ~= t.rank then
alerted[t.p] = t.rank
local msg = string.format("ALVO RARO: %s tem %s (%s)", t.p.Name, RANKN[t.rank], tostring(t.name))
note(msg); eyeAlertHook(msg, 12)
end
end
if not CFG.HuntEyes or not alive(LP.Character) then return end
local ls = legacyState()
if ls ~= "off" and ls ~= "monitor" then return end
for _, t in ipairs(list) do
if not retreatBusy and (huntSkip[t.p] or 0) < now and alive(t.p.Character) and root(t.p.Character) then
if huntAsk.ok and huntAsk.ok[t.p] then huntAsk.ok[t.p] = nil; begin(t, now); return end
if (huntAsk.ask[t.p] or 0) < now then
huntAsk.ask[t.p] = now + 45
local tp = t.p
alertHook(string.format("Cacar %s (%s)? Vai fazer a bolsa, atacar e pegar o olho.", tp.Name, RANKN[t.rank]),
function() huntAsk.ok[tp] = true end,
function() huntSkip[tp] = os.clock() + 600 end)
end
end
end
return
end
if retreatBusy then return end
local p = hunt.p
if not p or not p.Parent then huntEnd("alvo saiu do jogo; voltando as tarefas"); return end
if hunt.state == "bag" then
if Z.ensureBag() or now - hunt.bagT > 20 then hunt.state = "kill"; hunt.t0 = now end
return
end
if hunt.state == "kill" then
local c = p.Character
local rc = c and alive(c) and root(c)
if rc then
hunt.last = rc.Position
attack(c)
if not hunt.mode then hunt.mode = true; Mode.press() end
if CFG.JutsuSpam and #CFG.JutsuKeys > 0 then
local fr = chakraFrac()
if hunt.rech then
if (fr and fr >= CFG.ChakraResume) or (not fr and now - hunt.rech > 6) then stopCharge() end
elseif fr and fr <= CFG.ChakraLow then
hunt.rech = now
if CFG.ChargeFn then pcall(CFG.ChargeFn) elseif CFG.ChargeKey then setKey(CFG.ChargeKey, true); hunt.charging = true end
eyeAlertHook("Chakra baixo: recarregando (" .. p.Name .. ")", 8)
end
if not hunt.rech then
local run = UG.run or function(_, f) f() end
run(c, function()
for _, k in ipairs(CFG.JutsuKeys) do Z.ensureGuide(); Z.aimAt(c); tapKey(k); task.wait(0.08 + (math.random()-0.5)*0.048) end
end)
end
end
else
stopCharge(); hunt.state = "loot"; hunt.t0 = now
end
return
end
if hunt.state == "loot" then
if hunt.drop and not hunt.drop:IsDescendantOf(Workspace) then huntEnd("olho coletado; voltando as tarefas"); return end
local best, bd
for _, cand in ipairs(eyeCandidates()) do
if cand.ok and cand.inst.Parent then
local d = hunt.last and (cand.part.Position - hunt.last).Magnitude or 1e9
if d < 120 and (not bd or d < bd) then best, bd = cand.inst, d end
end
end
if best then hunt.drop = best; pickup(best)
elseif now - hunt.t0 > 12 then huntEnd("nenhum olho caiu; voltando as tarefas") end
if now - hunt.t0 > 40 then huntEnd("tempo esgotado no loot") end
end
end }
eyew.scan = scanTargets
end
def { id = "eyelevel", label = "Auto farm olhos (upar)", every = 0.5,
gate = function()
if not CFG.EyeLevelStep and not (CFG.UseMode and CFG.ModeKey and CFG.ModeKey ~= "") then return "upar olho: defina a tecla do modo (E) ou CFG.EyeLevelStep" end
return nil
end,
step = function()
if CFG.EyeLevelStep then CFG.EyeLevelStep(); return end
local tgt = nearest(enemies(false), CFG.Range)
if tgt then attack(tgt) end
local st = Mode.state()
if st == "ready" or (st == "unknown" and os.clock() - Mode.at > (CFG.EyeCycle or 8) + 2) then Mode.press() end
end }
local Genes = { n = 0, st = "idle", last = "-", src = "-", ui = nil }
do
local NONE = { nenhum = true, nenhuma = true, none = true, no = true, nao = true, ["0"] = true, ["-"] = true, [""] = true }
local function noneVal(v) return v == nil or NONE[normName(v)] == true end
function Genes.status(s)
Genes.msg = s
if Genes.ui then pcall(Genes.ui, string.format("Tentativas %d  |  %s", Genes.n, s)) end
end
function Genes.read()
if CFG.GeneReader then
local ok, v = pcall(CFG.GeneReader)
if ok and v ~= nil and tostring(v) ~= "" then return { blob = tostring(v), src = "leitor" } end
end
local a = HUD.atributo()
local opened = false
if (not a or not a.vis) and CFG.GeneOpenKey and CFG.GeneOpenKey ~= "" then
tapKey(CFG.GeneOpenKey); task.wait(0.7 + math.random() * 0.3)
a = HUD.atributo()
opened = a ~= nil and a.vis
end
if opened then tapKey(CFG.GeneOpenKey) end
if a then return { blob = a.val, src = a.vis and "carta Atributo" or "carta Atributo (fechada)" } end
return nil
end
function Genes.wants(blob)
local n = " " .. normName(blob or "") .. " "
for _, w in ipairs(CFG.WantedGenes) do
local nw = normName(w)
if nw ~= "" and string.find(n, " " .. nw .. " ", 1, true) then return w end
end
return nil
end
function Genes.isRare(r)
if r.rin then return true, "Rinnegan" end
if matchAny(r.blob or "", CFG.GeneRare) then return true, "raro" end
return false
end
Genes.ORDER = { 5, 4, 1, 2, 3 }
function Genes.nextMethod()
local cur = Genes.method or 5
for i, v in ipairs(Genes.ORDER) do if v == cur then return Genes.ORDER[i % #Genes.ORDER + 1] end end
return 5
end
function Genes.menuFind()
local out = { ok = false, items = {}, ask = false }
local ok, cg = pcall(function() return game:GetService("CoreGui") end)
if not ok or not cg then return out end
local ok2, ds = pcall(function() return cg:GetDescendants() end)
if not ok2 then return out end
out.ok = true
for _, d in ipairs(ds) do
if (d:IsA("TextLabel") or d:IsA("TextButton")) and d.Text and d.Text ~= "" and #d.Text < 80 then
local sg = d:FindFirstAncestorOfClass("ScreenGui")
if not (sg and gui and sg == gui) then
local t = normName(d.Text)
local vis = d.Visible
if vis then local a = d.Parent; while a and a:IsA("GuiObject") do if not a.Visible then vis = false; break end; a = a.Parent end end
if vis and d.AbsoluteSize.X > 0 then
if t == "regenerar" or t == "respawn" or t == "reaparecer" or t == "renascer" then out.items[#out.items + 1] = { inst = d, no = false }
elseif t == "nao regenerar" or t == "don t respawn" or t == "dont respawn" or t == "nao reaparecer" then out.items[#out.items + 1] = { inst = d, no = true }
elseif string.find(t, "quer mesmo", 1, true) or string.find(t, "really", 1, true) or string.find(t, "tem certeza", 1, true) or string.find(t, "are you sure", 1, true) then out.ask = true end
end
end
end
end
return out
end
function Genes.menuKill()
local vim = _VIM
local function key(code) pcall(function() vim:SendKeyEvent(true, code, false, game); task.wait(0.07 + (math.random()-0.5)*0.042); vim:SendKeyEvent(false, code, false, game) end) end
local f = Genes.menuFind()
if not (#f.items > 0 or f.ask) then key(Enum.KeyCode.Escape); task.wait(0.7 + math.random() * 0.3); f = Genes.menuFind() end
if not f.ask then
key(Enum.KeyCode.R); task.wait(0.7 + math.random() * 0.3); f = Genes.menuFind()
if not f.ask and f.ok then
for _, it in ipairs(f.items) do if not it.no then Spawn.click(it.inst:FindFirstAncestorWhichIsA("GuiButton") or it.inst, true); break end end
task.wait(0.7 + math.random() * 0.3); f = Genes.menuFind()
end
end
if f.ok and not f.ask then Core.event("genes: janela de confirmacao nao apareceu (menu Esc)") end
key(Enum.KeyCode.Return); task.wait(0.8 + math.random() * 0.3)
f = Genes.menuFind()
if f.ask or (#f.items > 0 and f.ok) then
local hasNo = false
for _, it in ipairs(f.items) do if it.no then hasNo = true end end
if hasNo then
local noI, best, bd
for _, it in ipairs(f.items) do if it.no then noI = it end end
for _, it in ipairs(f.items) do
if not it.no then
local d = (it.inst.AbsolutePosition - noI.inst.AbsolutePosition).Magnitude
if not bd or d < bd then best, bd = it, d end
end
end
if best then Spawn.click(best.inst:FindFirstAncestorWhichIsA("GuiButton") or best.inst, true) end
task.wait(0.8 + math.random() * 0.3)
end
end
f = Genes.menuFind()
if f.ok and (#f.items > 0 or f.ask) then key(Enum.KeyCode.Escape) end
end
function Genes.kill()
local h, c = hum(), LP.Character
if not (h and c) then return end
if CFG.RerollAction then pcall(CFG.RerollAction); return end
local m = Genes.method or ((CFG.GeneMethod or 0) > 0 and CFG.GeneMethod) or 5
Genes.method = m
Core.event("genes: matando (metodo " .. m .. ")")
if m == 5 then Genes.menuKill(); Genes.killAt = os.clock()
elseif m == 1 then h.Health = 0
elseif m == 2 then pcall(function() h:ChangeState(Enum.HumanoidStateType.Dead) end)
elseif m == 3 then pcall(function() c:BreakJoints() end)
else
local r = root(c)
if r then r.CFrame = CFrame.new(r.Position.X, (Workspace.FallenPartsDestroyHeight or -500) - 80, r.Position.Z) end
end
end
local function alertGene(why, blob)
local msg = "GENE " .. why .. ": " .. tostring(blob)
note(msg)
eyeAlertHook(msg, 600)
end
function Genes.step()
local now = os.clock()
local sc = Spawn.scan()
if sc and sc.visible then
if now - (Genes.clickAt or 0) > (Genes.vLast and 6 or 3) then
Genes.vFail = Genes.vFail or {}
if Genes.vLast then
Genes.vFail[Genes.vLast] = now
note("vila cheia ou recusou (" .. tostring(Genes.vLast) .. "): tentando outra")
end
local left = {}
for _, it in ipairs(sc.items) do
if (now - (Genes.vFail[it.name] or -1e9)) > 120 then left[#left + 1] = it end
end
if #left == 0 then Genes.vFail = {}; left = sc.items end
Genes.clickAt = now; Genes.clicks = (Genes.clicks or 0) + 1
local _, nm = Spawn.pick({ items = left, join = sc.join, visible = sc.visible }, Genes.clicks > 2)
Genes.vLast = nm
Genes.status("vila: " .. tostring(nm))
end
Genes.char = nil
return
end
Genes.clicks = 0
if alive(LP.Character) and root(LP.Character) then Genes.vLast, Genes.vFail = nil, {} end
local c = LP.Character
if not (c and alive(c) and root(c)) then
Genes.deadAt = Genes.deadAt or now
if Genes.st == "dying" and Genes.killAt and now - Genes.killAt > 6 and c and c.Parent and now - (Genes.escAt or 0) > 3 and not Spawn.menuBtn() then
Genes.escAt = now
Genes.kills = (Genes.kills or 0) + 1
if Genes.kills > 8 then
note("genes: o servidor nao registra a morte com nenhum metodo (8 tentativas). Parei; escolha outro metodo ou configure CFG.RerollAction")
byId.genes.request_off = true; return
end
Genes.method = Genes.nextMethod(); Genes.killAt = now
Genes.status("morte so local; tentando metodo " .. Genes.method)
Genes.kill()
end
if now - Genes.deadAt > 1.5 and now - (Genes.menuAt or 0) > 3 then
local b = Spawn.menuBtn()
if b then
Genes.menuAt = now; Genes.menuTries = (Genes.menuTries or 0) + 1
Spawn.click(b, Genes.menuTries > 2)
Genes.status("menu: " .. tostring(b.Text))
end
end
if now - Genes.deadAt > (CFG.GeneKillWait or 25) and not Genes.warned then
Genes.warned = true
note("genes: sem personagem e sem tela de vilas ha " .. math.floor(now - Genes.deadAt) .. "s (entre no jogo na mao e ligue de novo)")
end
return
end
Genes.deadAt, Genes.warned, Genes.menuTries = nil, nil, 0
if c ~= Genes.char then
Genes.char, Genes.bornAt, Genes.st, Genes.unread, Genes.kills = c, now, "reading", 0, 0
return
end
if Genes.st == "dying" then
if now - Genes.killAt > 3 then
Genes.kills = (Genes.kills or 0) + 1
if Genes.kills > 8 then
note("genes: o personagem nao morre com nenhum metodo (8 tentativas). Parei; configure CFG.RerollAction na aba Genes/Debug")
byId.genes.request_off = true; return
end
Genes.method = Genes.nextMethod(); Genes.killAt = now
Genes.status("morte nao pegou, tentando metodo " .. Genes.method); Genes.kill()
end
return
end
if now - Genes.bornAt < (CFG.GeneSettle or 2.5) then return end
local r = Genes.read()
if not r then
if now - Genes.bornAt < 8 then return end
Genes.unread = (Genes.unread or 0) + 1
Genes.bornAt = now
if Genes.unread >= 2 then
note("genes: nao consegui ler o gene (painel Eu / nome em cima da cabeca). Parei sem matar. Veja a aba Genes > Ler gene agora")
byId.genes.request_off = true
end
return
end
if Genes.prevBlob == r.blob and now - Genes.bornAt < 8 then return end
Genes.n += 1
Genes.last, Genes.src = r.blob, r.src
Genes.hist = Genes.hist or {}
Genes.hist[#Genes.hist + 1] = r.blob
if #Genes.hist > 200 then table.remove(Genes.hist, 1) end
Genes.seen = Genes.seen or {}
Genes.seen[r.blob] = (Genes.seen[r.blob] or 0) + 1
local wanted = #CFG.WantedGenes > 0 and Genes.wants(r.blob) ~= nil
local rare, rw = Genes.isRare(r)
if wanted then alertGene("DESEJADO", r.blob); Genes.status("achou: " .. r.blob); byId.genes.request_off = true; return end
if rare then
alertGene("RARO (" .. tostring(rw) .. ")", r.blob)
if CFG.GeneStopRare then Genes.status("raro: " .. r.blob); byId.genes.request_off = true; return end
end
if Genes.n >= (CFG.GeneMax or 1000) then note("genes: limite de tentativas"); byId.genes.request_off = true; return end
Genes.status(r.blob .. " (" .. r.src .. ") -> resetando")
Genes.prevBlob = r.blob
Genes.st, Genes.killAt = "dying", now
Genes.kill()
Genes.killAt = os.clock()
end
def { id = "genes", label = "Auto good genes (morre e renasce)", every = 0.4,
gate = function()
if #CFG.WantedGenes == 0 and not CFG.GeneStopRare then return "genes: informe os genes desejados (aba Genes) ou ligue 'parar nos raros'" end
if os.clock() - (Genes.armed or -99) > 20 then
Genes.armed = os.clock()
local okA, oh = pcall(HUD.overhead, LP)
local ageTxt = (okA and oh and oh.age) and (" Idade atual: " .. oh.age .. (oh.age >= 25 and " (JA E VELHO, pense bem!)" or "") .. ".") or ""
return "AVISO: vai MATAR o personagem atual (se nao estiver salvo, some pra sempre)." .. ageTxt .. " Ligue de novo em ate 20s p/ confirmar"
end
Genes.armed = nil
return nil
end,
start = function() pcall(Spawn.watch); Genes.method = nil; Genes.prevBlob = nil; Genes.n = 0; Genes.st = "idle"; Genes.char = nil; Genes.clicks = 0; Genes.status("iniciando (le o gene da vida atual antes de matar)") end,
stop = function() Genes.status("parado") end,
step = Genes.step }
end
local Lighting = game:GetService("Lighting")
local conns = {}
-- PlayerRemoving cleanup: limpa ESP imediatamente quando jogador sai
conns[#conns + 1] = Players.PlayerRemoving:Connect(function(p)
pcall(function()
if esp[p] then
pcall(function() esp[p].hl:Destroy(); esp[p].bb:Destroy() end)
esp[p] = nil
end
end)
end)
conns[#conns + 1] = LP.CharacterAdded:Connect(function(char)
Mode.on = false
-- limpa BodyForce residuais do personagem antigo
pcall(function() Z.hoverStop() end)
pcall(function() if legacy and legacy.bv then legacy.bv:Destroy(); legacy.bv = nil end end)
pcall(function() if UG and UG.isOn and UG.isOn() then UG.release() end end)
-- garante PlatformStand false no novo personagem
task.wait(0.8 + math.random() * 0.4)
pcall(function()
local h = char:FindFirstChildOfClass("Humanoid")
if h then h.PlatformStand = false end
end)
-- limpa qualquer BodyVelocity/BodyGyro/BodyPosition residual no novo char
pcall(function()
for _, d in ipairs(char:GetDescendants()) do
if d:IsA(_BV) or d:IsA(_BG) or d:IsA(_BP) then
pcall(function() d:Destroy() end)
end
end
end)
local f = byId.fly
if f and f.on then f.stop(); f.start() end
end)
-- Watchdog: limpa BodyForce orfaos a cada 8s quando nenhuma feature usa
task.spawn(function()
while task.wait(12 + math.random() * 4) do
pcall(function()
local c = LP.Character
if not c then return end
local flyOn = byId.fly and byId.fly.on
local killOn = byId.kill and byId.kill.on
local bossOn = byId.boss and byId.boss.on
local ugOn = UG and UG.isOn and UG.isOn()
local hideOn = byId.legacy_hide and byId.legacy_hide.on
if flyOn or killOn or bossOn or ugOn or hideOn then return end
local h = c:FindFirstChildOfClass("Humanoid")
if h and h.PlatformStand then h.PlatformStand = false end
for _, d in ipairs(c:GetDescendants()) do
if (d:IsA(_BV) or d:IsA(_BG) or d:IsA(_BP)) then
pcall(game.Destroy, d)
end
end
end)
end
end)
local function bossPats()
local out = {}
for _, b in pairs(CFG.BossTargets) do
if b.on then for _, x in ipairs(b.boss) do out[#out + 1] = x end end
end
for _, x in ipairs(CFG.BeastPatterns) do out[#out + 1] = x end
return out
end
local nespClear
do
local nc = {}
def { id = "noclip", label = "Noclip",
start = function()
nc.orig = setmetatable({}, { __mode = "k" })
nc.skip = 0; nc.skipMod = math.random(2, 5); nc._lastMod = os.clock()
nc._collisionPulse = 0
nc.c = RS.Stepped:Connect(function()
nc.skip += 1; if nc.skip % nc.skipMod ~= 0 then return end
local _now = os.clock()
if _now - nc._lastMod > (8 + math.random() * 12) then
nc._lastMod = _now; nc.skipMod = math.random(2, 5)
end
if nc.skip > 60 then nc.skip = 0 end
-- anti-detect: collision pulse — briefly restore every 5-10s to fool server raycasts
nc._collisionPulse = nc._collisionPulse + 1
if nc._collisionPulse > (300 + math.random(200)) then
nc._collisionPulse = 0
local c0 = LP.Character; if c0 then
for p in pairs(nc.orig or {}) do pcall(function() if p.Parent then p.CanCollide = true end end) end
task.delay(0.05 + math.random()*0.03, function()
local c1 = LP.Character; if not c1 then return end
for _, p in ipairs(c1:GetDescendants()) do
if p:IsA("BasePart") and p.CanCollide then nc.orig[p] = true; p.CanCollide = false end
end
end)
end
return
end
local c = LP.Character; if not c then return end
for _, p in ipairs(c:GetDescendants()) do
if p:IsA("BasePart") and p.CanCollide then nc.orig[p] = true; p.CanCollide = false end
end
end)
end,
stop = function()
if nc.c then nc.c:Disconnect(); nc.c = nil end
for p in pairs(nc.orig or {}) do pcall(function() if p.Parent then p.CanCollide = true end end) end
nc.orig = nil
end }
local sp = {}
def { id = "speed", label = "Velocidade / pulo", every = 0.1 + math.random() * 0.05,
start = function()
local h = hum()
if h then sp.ws, sp.jp, sp.uj = h.WalkSpeed, h.JumpPower, h.UseJumpPower end
end,
step = function()
local h = hum()
if h then
		local t = os.clock()
		local tw = CFG.WalkSpeed + math.sin(t * 0.3) * 0.8 + math.sin(t * 1.7) * 0.3 + (math.random() - 0.5) * 1.2
		local tj = CFG.JumpPower + math.sin(t * 0.5) * 0.6 + math.cos(t * 1.3) * 0.25 + (math.random() - 0.5) * 1
		h.UseJumpPower = true
task.spawn(function()
local steps = math.random(3,5)
local ows, ojs = h.WalkSpeed, h.JumpPower
for s = 1, steps do
h.WalkSpeed = ows + (tw - ows) * (s/steps) + (math.random()-0.5)*0.5
h.JumpPower = ojs + (tj - ojs) * (s/steps) + (math.random()-0.5)*0.3
task.wait(0.03 + math.random()*0.02)
end
h.WalkSpeed = tw; h.JumpPower = tj
end)
	end
end,
stop = function()
local h = hum()
if h and sp.ws then h.WalkSpeed = sp.ws; h.JumpPower = sp.jp; h.UseJumpPower = sp.uj end
end }
local ij = {}
def { id = "infjump", label = "Pulo infinito",
start = function()
local lastJump = 0
ij.c = UIS.JumpRequest:Connect(function()
	local now = os.clock()
	if now - lastJump < 0.12 + math.random() * 0.08 then return end
	lastJump = now
	local h = hum()
	if h then h:ChangeState(Enum.HumanoidStateType.Jumping) end
end)
end,
stop = function() if ij.c then ij.c:Disconnect(); ij.c = nil end end }
local fb = {}
def { id = "fullbright", label = "Fullbright", every = 1,
start = function()
fb.o = { Brightness = Lighting.Brightness, ClockTime = Lighting.ClockTime, FogEnd = Lighting.FogEnd,
GlobalShadows = Lighting.GlobalShadows, Ambient = Lighting.Ambient }
end,
step = function()
Lighting.Brightness = 1.8 + math.random() * 0.4; Lighting.ClockTime = 13.5 + math.random() * 1; Lighting.FogEnd = 8e5 + math.random() * 4e5
Lighting.GlobalShadows = false; Lighting.Ambient = Color3.new(0.95 + math.random()*0.05, 0.95 + math.random()*0.05, 0.95 + math.random()*0.05)
end,
stop = function() if fb.o then for k, v in pairs(fb.o) do Lighting[k] = v end end end }
local af = {}
def { id = "antiafk", label = "Anti-AFK",
start = function()
local vu = game:GetService("VirtualUser")
af.c = LP.Idled:Connect(function() vu:CaptureController(); vu:ClickButton2(Vector2.new()) end)
end,
stop = function() if af.c then af.c:Disconnect(); af.c = nil end end }
Z.Boss = { cache = setmetatable({}, { __mode = "k" }), seen = setmetatable({}, { __mode = "k" }) }
Z.BossDefs = {
{ key = "samehada", label = "Kisame", pats = { "kisame", "kizame", "kisami", "kisamee", "hoshigaki", "samehada", "samehade", "shark man", "homem tubarao" } },
{ key = "zabuza", label = "Zabuza", pats = { "zabuza", "zabusa", "zabuzza", "zabuza momochi", "momochi", "kubikiri", "kubikiribocho", "demon of the mist", "demonio da nevoa" } },
{ key = "madara", label = "Madara", pats = { "madara", "madarah", "uchiha madara", "madara uchiha" } },
}
function Z.Boss.names(m)
local out, n = { m.Name }, 0
local h = hum(m)
if h and h.DisplayName ~= "" and h.DisplayName ~= m.Name then out[#out + 1] = h.DisplayName end
for _, v in pairs(m:GetAttributes()) do if type(v) == "string" and #v < 60 then out[#out + 1] = v end end
for _, d in ipairs(m:GetDescendants()) do
n += 1; if n > 250 then break end
if (d:IsA("TextLabel") or d:IsA("TextBox")) and #d.Text > 0 and #d.Text < 60 then out[#out + 1] = d.Text
elseif d:IsA("StringValue") and #d.Value < 60 then out[#out + 1] = d.Value
elseif d:IsA("Tool") then out[#out + 1] = d.Name end
end
return out
end
function Z.Boss.id(m)
local c = Z.Boss.cache[m]
if c and os.clock() - c.t < 4 then return c.k, c.l, c.s, c.w end
if Players:GetPlayerFromCharacter(m) then return nil end
local bk, bl, bs, bw
local nm = Z.Boss.names(m)
for _, def in ipairs(Z.BossDefs) do
for _, name in ipairs(nm) do
local sc = smartScore(name, def.pats)
if sc >= math.max(CFG.FuzzyMin, 0.85) and (not bs or sc > bs) then bk, bl, bs, bw = def.key, def.label, sc, "nome parecido: " .. name end
end
end
if not bk then
for _, name in ipairs(nm) do
local ln = normName(name)
if string.find(ln, "boss", 1, true) or string.find(ln, "chefe", 1, true) then bk, bl, bs, bw = "boss", "Boss", 0.5, "texto: " .. name; break end
end
end
if not bk and CFG.BossHeur then
local h = hum(m)
if h and h.MaxHealth >= CFG.BossMinHP then bk, bl, bs, bw = "unknown", "Boss?", 0.3, "vida alta " .. math.floor(h.MaxHealth) end
end
Z.Boss.cache[m] = { t = os.clock(), k = bk, l = bl, s = bs, w = bw }
return bk, bl, bs, bw
end
function Z.Boss.scan()
local me, out = root(), {}
for _, m in ipairs(enemies(false)) do
if not Players:GetPlayerFromCharacter(m) then
local k, l, sc, why = Z.Boss.id(m)
local rt, h = root(m), hum(m)
if k and rt then
out[#out + 1] = { m = m, key = k, label = l, name = m.Name, why = why, hp = h and math.floor(h.Health) or 0,
max = h and math.floor(h.MaxHealth) or 0, dist = me and math.floor((rt.Position - me.Position).Magnitude) or 0 }
end
end
end
table.sort(out, function(a, b) return a.dist < b.dist end)
return out
end
def { id = "bosswatch", label = "Vigiar bosses (avisa quando spawnar)", every = 2, step = function()
local arr = Z.Boss.scan()
Z.Boss.live = Z.Boss.live or {}
local cur = {}
for _, b in ipairs(arr) do cur[b.m] = b.label end
for m, l in pairs(Z.Boss.live) do
if not cur[m] then
Z.Boss.live[m] = nil; Z.Boss.seen[m] = nil
if CFG.BossAlert then local msg = "BOSS SAIU: " .. l .. " (morreu ou sumiu)"; note(msg); Z.bannerEye(msg, 10) end
end
end
for m, l in pairs(cur) do Z.Boss.live[m] = l end
if Z.bossRefresh and os.clock() - (Z.bossLT or 0) > 4 then Z.bossLT = os.clock(); pcall(Z.bossRefresh, true) end
for _, b in ipairs(arr) do
if not Z.Boss.seen[b.m] then
Z.Boss.seen[b.m] = true
if CFG.BossAlert then
local rt = root(b.m)
local msg = "BOSS SPAWNOU: " .. b.label .. (b.name ~= b.label and (" (" .. b.name .. ")") or "") .. " a " .. b.dist .. "m"
.. ((rt and root()) and (" - " .. Z.dirText(root(), rt.Position)) or "")
note(msg); Z.bannerEye(msg, 15)
end
end
end
end }
local nesp = {}
local function nespDrop(m)
local o = nesp[m]
if o then pcall(function() o.hl:Destroy(); o.bb:Destroy() end); nesp[m] = nil end
end
function nespClear() for m in pairs(nesp) do nespDrop(m) end end
def { id = "esp_npc", label = "ESP NPCs / bosses", every = 0.4 + math.random() * 0.3, stop = nespClear, step = function()
local me, seen, count, bp = root(), {}, 0, bossPats()
for _, m in ipairs(enemies(false)) do
if not Players:GetPlayerFromCharacter(m) and count < 60 then
count += 1; seen[m] = true
local bk, bl = Z.Boss.id(m)
local isBoss = bk ~= nil or matchAny(m.Name, bp)
local o = nesp[m]
if not o then
local host = espHost()
local hl = Instance.new("Highlight")
hl.Name = _rn[math.random(#_rn)] .. math.random(100,999)
hl.FillTransparency = 0.75; hl.Adornee = m
local ok3 = pcall(function() hl.Parent = host end)
if not ok3 then pcall(function() hl.Parent = m end) end
local bb = Instance.new("BillboardGui")
bb.Name = _rn[math.random(#_rn)] .. math.random(100,999)
bb.Size = UDim2.fromOffset(320, 60); bb.AlwaysOnTop = true; bb.LightInfluence = 0
bb.StudsOffset = Vector3.new(0, 4.5, 0); bb.Adornee = root(m); bb.MaxDistance = 2000
local ok4 = pcall(function() bb.Parent = host end)
if not ok4 then pcall(function() bb.Parent = root(m) end) end
local tl = Instance.new("TextLabel")
tl.Size = UDim2.new(1, 0, 0.55, 0); tl.BackgroundTransparency = 1; tl.TextScaled = true
tl.TextStrokeTransparency = 0; tl.Font = Enum.Font.GothamBold; tl.Parent = bb
local hpBg = Instance.new("Frame")
hpBg.Name = "nb"; hpBg.Size = UDim2.new(0.88, 0, 0, 4); hpBg.Position = UDim2.new(0.06, 0, 0.58, 0)
hpBg.BackgroundColor3 = Color3.fromRGB(20, 20, 25); hpBg.BorderSizePixel = 0; hpBg.Parent = bb
Instance.new("UICorner", hpBg).CornerRadius = UDim.new(0, 2)
local nhpF = Instance.new("Frame")
nhpF.Name = "nf"; nhpF.Size = UDim2.fromScale(1, 1); nhpF.BorderSizePixel = 0; nhpF.Parent = hpBg
Instance.new("UICorner", nhpF).CornerRadius = UDim.new(0, 2)
local tl2 = Instance.new("TextLabel")
tl2.Size = UDim2.new(1, 0, 0.38, 0); tl2.Position = UDim2.fromScale(0, 0.62)
tl2.BackgroundTransparency = 1; tl2.TextStrokeTransparency = 0.3
tl2.TextScaled = true; tl2.Font = Enum.Font.Gotham; tl2.Parent = bb
o = { hl = hl, bb = bb, tl = tl, tl2 = tl2, nhpF = nhpF }; nesp[m] = o
end
local col = isBoss and Color3.fromRGB(255, 140, 0) or Color3.fromRGB(255, 220, 60)
local h = hum(m)
local _rm = root(m)
if not _rm then nesp[m] = nil; pcall(function() o.hl:Destroy(); o.bb:Destroy() end); continue end
local dist = me and math.floor((_rm.Position - me.Position).Magnitude) or 0
local shown = bl and (bl .. ((m.Name ~= bl and bk ~= "unknown" and bk ~= "boss") and (" (" .. m.Name .. ")") or (bk == "unknown" and (" " .. m.Name) or ""))) or m.Name
local frac = h and math.clamp(h.Health / math.max(h.MaxHealth, 1), 0, 1) or 1
o.nhpF.Size = UDim2.fromScale(frac, 1)
o.nhpF.BackgroundColor3 = Color3.fromHSV(frac * 0.33, 0.9, 1)
-- atualiza adornee do billboard para root atual
pcall(function() o.bb.Adornee = _rm end)
if isBoss then
col = Color3.fromHSV(frac * 0.33, 0.9, 1)
if o.hl then local _tb = os.clock(); o.hl.FillTransparency = 0.42 + 0.18 * math.sin(_tb * 2.1) + 0.06 * math.cos(_tb * 4.7) end
o.bb.Size = UDim2.fromOffset(440, 95)
local phase = frac > 0.66 and "FASE 1" or (frac > 0.33 and "⚡FASE 2" or "🔥FASE 3")
local dps = ""
if h then
local now = os.clock()
o._lastHP = o._lastHP or h.Health; o._lastT = o._lastT or now
if now - (o._lastT or 0) > 2 then
local dmg = (o._lastHP or h.Health) - h.Health
local dt = now - (o._lastT or now)
if dmg > 0 and dt > 0 then dps = string.format(" DPS:%.0f", dmg / dt) end
o._lastHP = h.Health; o._lastT = now
end
end
local fighters = 0
pcall(function()
local bpos = _rm.Position
for _, p in ipairs(Players:GetPlayers()) do
if p ~= LP and p.Character then
local rpc = root(p.Character)
if rpc and (rpc.Position - bpos).Magnitude < 40 then fighters = fighters + 1 end
end
end
end)
local fightTxt = fighters > 0 and (" 👥" .. fighters) or ""
o.tl.Text = "💀 BOSS " .. shown .. " [" .. phase .. "]" .. fightTxt
o.tl2.Text = string.format("%d%% (%d/%d)%s | %dm %s", math.floor(frac * 100), h and math.floor(h.Health) or 0,
h and math.floor(h.MaxHealth) or 0, dps, dist, Z.dirText(me, _rm.Position))
else
if o.hl then o.hl.FillTransparency = 0.75 end
o.bb.Size = UDim2.fromOffset(280, 50)
o.tl.Text = shown
o.tl2.Text = string.format("[%d] %dm %s", h and math.floor(h.Health) or 0, dist, Z.dirText(me, _rm.Position))
end
if o.hl then o.hl.Enabled = isBoss or dist <= 500; if o.hl.Enabled then o.hl.OutlineColor = col end end
o.tl.TextColor3 = col; o.tl2.TextColor3 = isBoss and col or Color3.fromRGB(190, 190, 190)
o.bb.Enabled = isBoss or dist <= 500
end
end
for m in pairs(nesp) do
if not seen[m] or not m.Parent then nespDrop(m) end
end
end }
end
local refreshUI = function() end
function Z.ensureGuide()
CFG.GuideScript = true; CFG.GuideArgs = true
if not Guide.on and byId.guide then Guide.autoOn = true; setFeature(byId.guide, true) end
end
function Z.whyText()
local L = {}
local c = LP.Character
local okA, vivo = pcall(function() return c and alive(c) and root(c) end)
L[#L + 1] = "Personagem: " .. ((okA and vivo) and "vivo" or "morto ou sem personagem (combate nao age)")
local okE, ne = pcall(function() return #enemies(false) end)
L[#L + 1] = "Inimigos vivos no mapa: " .. (okE and ne or "?") .. " | alcance: " .. tostring(CFG.Range)
L[#L + 1] = "Executor: hook=" .. tostring(hookmetamethod ~= nil) .. " getconnections=" .. tostring(getconnections ~= nil)
.. " fireprompt=" .. tostring(fireproximityprompt ~= nil)
L[#L + 1] = "Remote de ataque: " .. (CFG.AttackRemote and tostring(CFG.AttackRemote.Name) or "nao aprendido (ataca por clique M1)") .. " | teleguiado: " .. (Guide.on and "ligado" or "desligado")
local w = Z.WHY.combate
if w then L[#L + 1] = string.format("Dano: %s (%.0fs atras)", w.txt, os.clock() - w.at) end
local any = false
for _, f in ipairs(features) do
if f.on then
any = true
local pf, wf = Core.perf[f.id], Z.WHY[f.id]
L[#L + 1] = string.format("- %s: rodou %d vezes | %s", f.label, pf and pf.n or 0,
wf and string.format("%s (%.0fs atras)", wf.txt, os.clock() - wf.at) or "sem motivo registrado")
end
end
if not any then L[#L + 1] = "Nenhuma funcao ligada." end
return table.concat(L, "\n")
end
function setFeature(f, on)
if f.on == on then return end
if on then
local why = f.gate and f.gate()
if why then note(why); return end
f.on = true; f.request_off = false; f.errs = 0
Core.event("LIGOU " .. f.id)
local okS, eS = pcall(function() if f.start then f.start() end end)
if not okS then
Core.err(f.id, "start: " .. tostring(eS))
f.on = false; pcall(function() if f.stop then f.stop() end end)
note(f.label .. ": falhou ao ligar (aba Debug > Registro de erros)")
refreshUI(); return
end
if f.step then
f.tok = (f.tok or 0) + 1
local tok = f.tok
task.spawn(function()
f.thr = (f.thr or 0) + 1
if AUTO[f.id] and Job.ensure then pcall(Job.ensure, f.id) end
while f.on and f.tok == tok do
local ok, e = true, nil
if not ((stealthPaused or huntBusy or retreatBusy) and AUTO[f.id]) then
local t0 = os.clock()
ok, e = pcall(f.step)
local dt = os.clock() - t0
local pf = Core.perf[f.id]
if not pf then pf = { n = 0, total = 0, max = 0 }; Core.perf[f.id] = pf end
pf.n += 1; pf.total += dt; pf.last = dt
if dt > pf.max then pf.max = dt end
end
if ok then f.errs = 0
else
f.errs = (f.errs or 0) + 1
Core.err(f.id, tostring(e))
if f.errs == 1 or f.errs % 25 == 0 then end
if f.errs >= (CFG.ErrStop or 12) then
f.request_off = true
Core.event("AUTO-STOP " .. f.id .. " (" .. f.errs .. " erros seguidos)")
note(f.label .. ": desligado apos " .. f.errs .. " erros seguidos (Debug > Registro de erros)")
else
task.wait(math.min(4, 0.15 * f.errs))
end
end
if f.request_off then setFeature(f, false); break end
local base = f.every or 0.25
task.wait(base + (math.random() - 0.5) * base * 0.3)
end
f.thr = f.thr - 1
end)
end
else
f.on = false
Core.event("DESLIGOU " .. f.id)
if f.stop then
local okP, eP = pcall(f.stop)
if not okP then Core.err(f.id, "stop: " .. tostring(eP)) end
end
end
refreshUI()
end
local function dump()
local L = {}
local function add(s) L[#L + 1] = s end
add("== Remotes ==")
local n = 0
for _, d in ipairs(game:GetDescendants()) do
if (d:IsA("RemoteEvent") or d:IsA("RemoteFunction") or d:IsA("UnreliableRemoteEvent"))
and not d:IsDescendantOf(CoreGui) then
n += 1; if n > 400 then add("... truncado"); break end
add(d.ClassName .. "  " .. d:GetFullName())
end
end
add("== Tools (Backpack/Character) ==")
for _, t in ipairs(LP.Backpack:GetChildren()) do add("Backpack: " .. t.Name) end
if LP.Character then
for _, t in ipairs(LP.Character:GetChildren()) do if t:IsA("Tool") then add("Equipped: " .. t.Name) end end
end
add("== Atributos Player ==")
for k, v in pairs(LP:GetAttributes()) do add(k .. " = " .. tostring(v)) end
add("== Atributos Character ==")
if LP.Character then for k, v in pairs(LP.Character:GetAttributes()) do add(k .. " = " .. tostring(v)) end end
add("== leaderstats / Values no Player ==")
for _, d in ipairs(LP:GetDescendants()) do
if d:IsA("ValueBase") then add(d:GetFullName() .. " = " .. tostring(d.Value)) end
end
add("== Interactables (por nome do pai, top 60) ==")
local cnt = {}
for _, e in ipairs(interactables()) do
local k = e.inst.Parent and e.inst.Parent.Name or "?"
cnt[k] = (cnt[k] or 0) + 1
end
local arr = {}
for k, v in pairs(cnt) do arr[#arr + 1] = { k, v } end
table.sort(arr, function(a, b) return a[2] > b[2] end)
for i = 1, math.min(60, #arr) do add(arr[i][1] .. "  x" .. arr[i][2]) end
add("== Candidatos a vila ==")
for _, v in ipairs(CFG.Villages or {}) do add("CFG: " .. v.name) end
add("== Textos na GUI (age/idade/family/clan/gene/sharingan/rinnegan) ==")
local hits = 0
for _, d in ipairs(LP.PlayerGui:GetDescendants()) do
if (d:IsA("TextLabel") or d:IsA("TextButton")) and d.Text ~= ""
and matchAny(d.Text, { "age", "idade", "family", "clan", "gene", "sharingan", "rinnegan" }) then
hits += 1; if hits > 80 then break end
add(d:GetFullName() .. " : " .. d.Text)
end
end
local txt = table.concat(L, "\n")
local _dumpFile = "rc_" .. tostring(game.PlaceId) .. "_d.txt"
if writefile then pcall(writefile, _dumpFile, txt) end
if setclipboard then pcall(setclipboard, txt) end
note("Dump pronto" .. (writefile and (", " .. _dumpFile) or "") .. (setclipboard and ", clipboard" or ""))
end
local logOn, hooked, learning = false, false, false
local learnData = {}
local learnLast
local macro = {}
function Z.fmtArg(v)
local t = typeof(v)
if t == "Instance" then return v:GetFullName() end
if t == "table" then return "{table}" end
return tostring(v)
end
local function ensureHook()
if hooked then return true end
if not (hookmetamethod and getnamecallmethod) then note("executor sem hookmetamethod"); return false end
local old
old = hookmetamethod(game, "__namecall", (newcclosure or function(f) return f end)(function(self, ...)
local m = getnamecallmethod()
if checkcaller and not checkcaller() then
if m == "GetChildren" or m == "GetDescendants" or m == "FindFirstChild" or m == "FindFirstChildOfClass" or m == "FindFirstChildWhichIsA" or m == "WaitForChild" or m == "FindFirstAncestor" or m == "FindFirstAncestorOfClass" or m == "FindFirstAncestorWhichIsA" then
if self == (gethui and gethui() or CoreGui) then
return old(self, ...)
end
-- filter our injected body movers from character scans
if typeof(self) == "Instance" and self:IsA("Model") and self:FindFirstChildOfClass("Humanoid") then
if m == "GetChildren" or m == "GetDescendants" then
local result = old(self, ...)
local filtered = {}
for _, v in ipairs(result) do
if not (v:IsA(_BV) or v:IsA(_BG) or v:IsA(_BP)) then
filtered[#filtered + 1] = v
end
end
return filtered
end
if (m == "FindFirstChild" or m == "FindFirstChildOfClass" or m == "FindFirstChildWhichIsA") then
local arg1 = select(1, ...)
if type(arg1) == "string" and (arg1 == _BV or arg1 == _BG or arg1 == _BP) then
return nil
end
end
end
end
-- anti-detect: spoof Humanoid:GetState() to Running when flying/noclipping
if m == "GetState" and typeof(self) == "Instance" and self:IsA("Humanoid") and not (checkcaller and checkcaller()) then
local st = old(self, ...)
if st == Enum.HumanoidStateType.Physics or st == Enum.HumanoidStateType.Freefall
or st == Enum.HumanoidStateType.StrafingNoPhysics or st == Enum.HumanoidStateType.FallingDown then
return Enum.HumanoidStateType.Running
end
return st
end
-- anti-detect: block ChangeState to Freefall/Physics detection (from AC scripts)
if m == "ChangeState" and typeof(self) == "Instance" and self:IsA("Humanoid") and not (checkcaller and checkcaller()) then
local args = {...}
local newState = args[1]
if newState == Enum.HumanoidStateType.Physics or newState == Enum.HumanoidStateType.Freefall then
return old(self, Enum.HumanoidStateType.Running)
end
end
-- anti-detect: spoof GetStateEnabled
if m == "GetStateEnabled" and typeof(self) == "Instance" and self:IsA("Humanoid") and not (checkcaller and checkcaller()) then
local args = {...}
if args[1] == Enum.HumanoidStateType.Freefall or args[1] == Enum.HumanoidStateType.FallingDown then
return true
end
end
if m == "IsA" or m == "GetPropertyChangedSignal" or m == "GetFullName" or m == "GetDebugId" or m == "Clone" or m == "GetAttribute" or m == "GetAttributes" or m == "SetAttribute" or m == "Destroy" or m == "ClearAllChildren" or m == "GetService" or m == "WaitForChild" or m == "Connect" or m == "Once" or m == "Wait" or m == "DisconnectAll" or m == "MoveTo" or m == "SetPrimaryPartCFrame" or m == "GetMass" or m == "GetBoundingBox" or m == "GetPivot" or m == "GetExtentsSize" or m == "GetTouchingParts" or m == "GetConnectedParts" or m == "GetJoints" or m == "GetRootPart" or m == "Raycast" or m == "FindPartOnRay" or m == "FindPartOnRayWithWhitelist" or m == "FindPartOnRayWithIgnoreList" or m == "GetPartsInPart" or m == "GetPartBoundsInBox" or m == "GetPartBoundsInRadius" or m == "HasTag" or m == "GetTags" or m == "AddTag" or m == "RemoveTag" or m == "GetAttributeChangedSignal" or m == "IsDescendantOf" or m == "IsAncestorOf" or m == "GetNetworkOwner" or m == "SetNetworkOwner" or m == "GetPlayer" or m == "GetPlayers" or m == "Kick" or m == "ClearCharacterAppearance" or m == "LoadCharacter" or m == "GetFriendsAsync" or m == "GetRankInGroup" or m == "GetRoleInGroup" or m == "IsInGroup" or m == "UserHasBadgeAsync" or m == "AwardBadge" or m == "PromptPurchase" or m == "PromptGamePassPurchase" or m == "PlayerOwnsAsset" or m == "UserOwnsGamePassAsync" or m == "GetProductInfo" or m == "Serialize" or m == "Lerp" or m == "Inverse" or m == "ToWorldSpace" or m == "ToObjectSpace" or m == "PointToWorldSpace" or m == "PointToObjectSpace" then
return old(self, ...)
end
-- filter BillboardGui/Highlight from character scans (ESP detection)
if (m == "GetChildren" or m == "GetDescendants") and typeof(self) == "Instance" then
local isCoreOrHui = (self == CoreGui or (gethui and self == gethui()))
if isCoreOrHui then
local result = old(self, ...)
local filtered = {}
for _, v in ipairs(result) do
if not (v:IsA("BillboardGui") or v:IsA("Highlight")) then
filtered[#filtered + 1] = v
end
end
return filtered
end
end
-- anti-detect: filter ESP GUIs from GetGuiObjectsAtPosition (some ACs use this)
if m == "GetGuiObjectsAtPosition" and typeof(self) == "Instance" and not (checkcaller and checkcaller()) then
local result = old(self, ...)
if typeof(result) == "table" then
local filtered = {}
for _, v in ipairs(result) do
local dominated = false
pcall(function()
local p = v
for _ = 1, 10 do
if not p or not p.Parent then break end
if p:IsA("BillboardGui") or p:IsA("Highlight") or p:IsA("ScreenGui") then
local par = p.Parent
if par == CoreGui or (gethui and par == gethui()) then dominated = true; break end
end
p = p.Parent
end
end)
if not dominated then filtered[#filtered + 1] = v end
end
return filtered
end
end
end
-- Anti-detect: honeypot remote protection - block OUR script from firing trap remotes
if (m == "FireServer" or m == "InvokeServer") and (checkcaller and checkcaller()) then
local _blocked = false
pcall(function()
if typeof(self) == "Instance" then
local fn = self:GetFullName():lower()
if fn:find("honeypot") or fn:find("anticheat") or fn:find("anti_cheat") or fn:find("ac_trap") or fn:find("detection") or fn:find("exploit") or fn:find("ban") or fn:find("report") or fn:find("flagplayer") then
_blocked = true
end
end
end)
if _blocked then return nil end
end
-- Anti-detect: per-remote rate limiting + global burst prevention (throttle OUR calls)
if (m == "FireServer" or m == "InvokeServer") and (checkcaller and checkcaller()) then
local _now = os.clock()
if not Z._remoteRates then Z._remoteRates = setmetatable({}, {__mode="k"}); Z._lastRemote = 0; Z._remoteGlobal = 0; Z._remoteGlobalT = _now end
-- per-remote throttle
local _rr = Z._remoteRates[self]
if not _rr then _rr = {t = 0, n = 0}; Z._remoteRates[self] = _rr end
local _perGap = _now - _rr.t
if _perGap < 0.03 then _rr.n = _rr.n + 1 else _rr.n = math.max(_rr.n - 1, 0) end
if _rr.n > 8 then -- same remote fired too fast
task.wait(0.01 + math.random() * 0.02)
_rr.n = 6
end
_rr.t = _now
-- global burst prevention
Z._remoteGlobal = Z._remoteGlobal + 1
if _now - Z._remoteGlobalT > 1 then Z._remoteGlobal = 1; Z._remoteGlobalT = _now end
if Z._remoteGlobal > 30 then -- >30 remotes/second = suspicious
task.wait(0.005 + math.random() * 0.01)
end
-- same-frame detection
local _gap = _now - Z._lastRemote
if _gap < 0.016 then
task.wait(math.random() * 0.008 + 0.002)
end
Z._lastRemote = os.clock()
end
-- Silent aim handled below (Guide.rewrite single pass)
if (logOn or learning) and (m == "FireServer" or m == "InvokeServer") and not (checkcaller and checkcaller()) then
local args = table.pack(...)
pcall(function()
if logOn then
local parts = {}
for i = 1, args.n do parts[i] = Z.fmtArg(args[i]) end
-- remote log removed
end
if learning then
local e = learnData[self]
if not e then e = { n = 0 }; learnData[self] = e end
e.n += 1; e.args = args; learnLast = { r = self, args = args }
end
end)
end
if (m == "FireServer" or m == "InvokeServer") and Guide.active and Guide.active() and CFG.GuideArgs and Guide.inWindow(self) and not (checkcaller and checkcaller()) then
local args = table.pack(...)
local ok, changed = pcall(Guide.rewrite, args, self)
if setnamecallmethod then setnamecallmethod(m) end
if ok and changed then return old(self, table.unpack(args, 1, args.n)) end
end
if setnamecallmethod then setnamecallmethod(m) end
return old(self, ...)
end))
hooked = true
return true
end
function Z.setRemoteLog(on)
if on and not ensureHook() then return end
logOn = on
note("Remote log " .. (on and "ON" or "OFF"))
end
function Z.installAttack(remote, tpl)
CFG.AttackRemote = remote
CFG.AttackArgs = function(target)
local out = {}
for i = 1, tpl.n do
local v, t = tpl[i], typeof(tpl[i])
if t == "Instance" then
if v:IsA("Model") and v ~= LP.Character and v:FindFirstChildOfClass("Humanoid") then out[i] = target
elseif v:IsA("BasePart") and not (LP.Character and v:IsDescendantOf(LP.Character)) then
local rt = root(target)
out[i] = target:FindFirstChild(v.Name) or rt or v
else out[i] = v end
elseif t == "Vector3" then local rt = root(target); out[i] = rt and rt.Position or v
elseif t == "CFrame" then local rt = root(target); out[i] = rt and rt.CFrame or v
else out[i] = v end
end
return table.unpack(out, 1, tpl.n)
end
end
Z.autoTries = 0
function Z.autoLearnAttack(target)
if CFG.AttackRemote or Z.autoTries >= 4 or learning or not ensureHook() then return end
Z.autoTries += 1
learnData = {}; learning = true
task.delay(0.7, function()
learning = false
local bestR, bestE
for r, e in pairs(learnData) do
for i = 1, e.args.n do
local v = e.args[i]
if typeof(v) == "Instance" and (v == target or v:IsDescendantOf(target)) then
if not bestE or e.n > bestE.n then bestR, bestE = r, e end
break
end
end
end
if bestR then Z.installAttack(bestR, bestE.args); note("ataque auto-aprendido: " .. bestR.Name) end
end)
end
function Z.learnAttack(secs)
if not ensureHook() then return end
learnData = {}; learning = true
note("Aprendendo: ataque um inimigo por " .. secs .. "s (de novo e de novo)")
task.spawn(function()
task.wait(secs)
learning = false
local best, bn
for r, e in pairs(learnData) do
-- learn log removed
if not bn or e.n > bn then best, bn = r, e.n end
end
if not best then note("Aprendizado: nenhum FireServer capturado"); return end
local tpl = learnData[best].args
local parts = {}
for i = 1, tpl.n do parts[i] = Z.fmtArg(tpl[i]) end
-- learn log removed for stealth
Z.installAttack(best, tpl)
note("Ataque aprendido: " .. best.Name .. " (confira no console)")
end)
end
function Z.learnMacro(secs)
if not ensureHook() then return end
learnData = {}; learnLast = nil; learning = true
note("Gravando: faca a acao UMA vez (" .. secs .. "s)")
task.spawn(function()
task.wait(secs)
learning = false
if not learnLast then note("Nenhuma acao capturada"); return end
macro.r, macro.args = learnLast.r, learnLast.args
note("Acao gravada: " .. macro.r.Name)
end)
end
function Z.learnSave(secs)
if not ensureHook() then return end
learnData = {}; learnLast = nil; learning = true
note("Gravando: faca a acao de SALVAR o personagem UMA vez (" .. secs .. "s)")
task.spawn(function()
task.wait(secs)
learning = false
if not learnLast then note("Nenhuma acao capturada"); return end
saveAct.r, saveAct.args = learnLast.r, learnLast.args
note("Acao de salvar gravada: " .. saveAct.r.Name .. " (so executa com sua autorizacao)")
end)
end
do
local acts = {}
local HINT = {
farm_wood = { "lumberjack", "woodcutter", "lenhador", "wood", "madeira" },
farm_stone = { "miner", "mineiro", "stone", "pedra" },
farm_bone = { "hunter", "cacador", "bone", "osso" },
farm_rope = { "rope", "corda", "weaver", "tecelao" },
farm_cloth = { "tailor", "alfaiate", "weaver", "tecelao", "cloth", "tecido" },
kill = { "warrior", "guerreiro", "fighter", "lutador", "ninja", "shinobi" },
pvp = { "warrior", "guerreiro", "fighter", "lutador", "ninja", "shinobi" },
boss = { "warrior", "guerreiro", "fighter", "lutador", "ninja", "shinobi" },
eyes = { "warrior", "guerreiro", "fighter", "lutador", "ninja", "shinobi" },
hunt = { "warrior", "guerreiro", "fighter", "lutador", "ninja", "shinobi" },
}
local function resolve(path)
local cur = game
for seg in string.gmatch(path, "[^%.]+") do
local nx = cur:FindFirstChild(seg)
if not nx and cur == game then pcall(function() nx = game:GetService(seg) end) end
if not nx then return nil end
cur = nx
end
return cur
end
local function getAct(name)
if acts[name] then return acts[name] end
local a = CFG.JobActs[name]
if a and a.path then
local r = resolve(a.path)
if r then acts[name] = { r = r, args = a.args, n = #a.args, idx = a.idx }; return acts[name] end
end
return nil
end
local function known()
local out, seen = {}, {}
local function add(n) if n and not seen[n] then seen[n] = true; out[#out + 1] = n end end
pcall(Job.scanSeen)
for _, n in ipairs(CFG.JobNames) do add(n) end
for n in pairs(CFG.JobActs) do add(n) end
for n in pairs(Job.seen) do add(n) end
for n in pairs(acts) do add(n) end
table.sort(out)
return out
end
Job.known = known
local function canon(name)
local best, bs = nil, 0
for _, k in ipairs(known()) do
local sc = math.max(smartScore(k, { name }), smartScore(name, { k }))
if sc > bs then best, bs = k, sc end
end
return (best and bs >= CFG.FuzzyMin) and best or name
end
function Job.same(a, b)
if not a or not b then return false end
local x, y = normName(a), normName(b)
if x == y then return true end
local function stem(t) return (string.gsub(t, "[aoes]$", "")) end
if stem(x) == stem(y) then return true end
return smartScore(a, { b }) >= 0.9
end
Job.seen = {}
function Job.scanSeen()
if os.clock() - (Job.seenAt or -99) < 20 then return end
Job.seenAt = os.clock()
for _, p in ipairs(Players:GetPlayers()) do
local ok, oh = pcall(HUD.overhead, p)
if ok and oh and oh.job and #oh.job < 30 then Job.seen[oh.job] = true end
end
end
function Job.current()
if not CFG.JobReader then
local ok, oh = pcall(HUD.overhead, LP)
return (ok and oh and oh.job) or nil
end
local ok, v = pcall(CFG.JobReader)
return (ok and v ~= nil) and tostring(v) or nil
end
function Job.switch(name)
if not name or name == "" then note("digite o nome do trabalho"); return false end
name = canon(name)
local a = getAct(name)
local args, n
if a then args, n = a.args, a.n
else
for _, k in ipairs(known()) do
local t = getAct(k)
if t and t.idx then
args = {}
for i = 1, t.n do args[i] = t.args[i] end
args[t.idx] = name; n = t.n; a = t; break
end
end
end
if not a then note("sem acao de trocar trabalho gravada (aba Jobs > Gravar troca)"); return false end
local ok = pcall(function()
if a.r:IsA("RemoteFunction") then a.r:InvokeServer(table.unpack(args, 1, n)) else a.r:FireServer(table.unpack(args, 1, n)) end
end)
note(ok and ("trabalho -> " .. name) or "falha ao trocar de trabalho")
return ok
end
function Job.record(name, secs)
if not name or name == "" then note("digite o nome do trabalho antes"); return end
if not ensureHook() then return end
learnData = {}; learnLast = nil; learning = true
note("Gravando: troque para '" .. name .. "' na mao agora (" .. secs .. "s)")
task.spawn(function()
task.wait(secs); learning = false
local L = learnLast
if not L then note("Nenhuma acao capturada"); return end
local n, idx, prim = L.args.n, nil, true
for i = 1, n do
local v = L.args[i]
local t = type(v)
if t ~= "string" and t ~= "number" and t ~= "boolean" then prim = false end
if t == "string" and not idx and smartScore(v, { name }) >= 0.9 then idx = i end
end
acts[name] = { r = L.r, args = L.args, n = n, idx = idx }
if prim then
local arr = {}
for i = 1, n do arr[i] = L.args[i] end
CFG.JobActs[name] = { path = L.r:GetFullName(), args = arr, idx = idx }
end
note("Troca gravada: " .. L.r.Name .. (idx and " (serve p/ qualquer trabalho)" or " (so este trabalho: nome nao aparece nos args)"))
end)
end
function Job.need(fid)
local o = CFG.JobFor[fid]
if o and o ~= "" then return canon(o) end
local hints = HINT[fid]
if not hints then return nil end
local best, bs = nil, 0
for _, k in ipairs(known()) do
local sc = smartScore(k, hints)
if sc > bs then best, bs = k, sc end
end
return (best and bs >= CFG.FuzzyMin) and best or nil
end
function Job.ensure(fid)
if not CFG.AutoJob then return true end
local need = Job.need(fid)
if not need then return true end
local cur = Job.current()
if Job.same(cur, need) then return true end
if not cur and Job.last == need then return true end
if Job.lastTry == need and os.clock() - (Job.switchAt or 0) < 4 then return false end
for _ = 1, 2 do
Job.switchAt = os.clock(); Job.lastTry = need
if not Job.switch(need) then return false end
Job.last = need
local reads = false
for _ = 1, 8 do
task.wait(0.4 + math.random() * 0.2)
local c = Job.current()
if c then reads = true; if Job.same(c, need) then return true end end
end
if not reads then task.wait(0.8 + math.random() * 0.4); return true end
note("trabalho: a leitura ainda mostra outro; tentando de novo")
end
note("trabalho: nao consegui trocar para " .. tostring(need))
return false
end
function Job.analyze()
local lines = {}
for fid in pairs(HINT) do lines[#lines + 1] = fid .. " -> " .. tostring(Job.need(fid) or "(nenhum trabalho conhecido combina)") end
table.sort(lines)
local txt = "trabalho atual: " .. tostring(Job.current() or "?") .. "\n" .. table.concat(lines, "\n")
note(txt)
if setclipboard then pcall(setclipboard, txt) end
note("Analise de trabalhos pronta (console / clipboard)")
end
function Job.forget() acts = {}; CFG.JobActs = {}; note("trocas de trabalho gravadas apagadas") end
end
do
local ug = { on = false, tok = 0 }
local function enter(r)
if ug.on then return end
ug.on = true; ug.last = os.clock()
ug.noclipWas = byId.noclip.on
setFeature(byId.noclip, true)
local bv = mkBV(nil, {})
-- name set by mkBV
bv.MaxForce = V3one * (4.5e4 + math.random()*1e4); bv.Velocity = V3zero; bv.Parent = r
ug.bv = bv
ug.hb = RS.Heartbeat:Connect(function() if os.clock() - ug.last > 4 then UG.release() end end)
end
function UG.isOn() return ug.on end
function UG.release()
if not ug.on then return end
ug.on = false
if ug.hb then ug.hb:Disconnect(); ug.hb = nil end
pcall(function() if ug.bv then ug.bv:Destroy() end end); ug.bv = nil
if not ug.noclipWas then setFeature(byId.noclip, false) end
local r = root()
if r and ug.surf then r.CFrame = ug.surf end
end
function UG.surface(tr)
local r = root(); if not r then return end
enter(r)
ug.last = os.clock(); ug.tok += 1
ug.surf = CFrame.lookAt(tr.Position - tr.CFrame.LookVector * CFG.NearDist, tr.Position)
if (r.Position - ug.surf.Position).Magnitude > 4 then r.CFrame = ug.surf
else CFG.tpS.skip += 1 end
if ug.bv then ug.bv.Velocity = V3zero end
end
function UG.hide(tr)
local r = root()
if not (r and ug.on and tr.Parent) then return end
local y = tr.Position.Y - 3
pcall(function()
local rp = RaycastParams.new()
rp.FilterType = Enum.RaycastFilterType.Exclude
rp.FilterDescendantsInstances = { LP.Character, tr.Parent }
local hit = Workspace:Raycast(tr.Position, Vector3.new(0, -400, 0), rp)
if hit then y = hit.Position.Y end
end)
y = math.max(y - CFG.AttackDepth - math.random(0, 8), Workspace.FallenPartsDestroyHeight + 30)
local dest = Vector3.new(tr.Position.X + (math.random()-0.5)*2, y, tr.Position.Z + (math.random()-0.5)*2)
if (r.Position - dest).Magnitude < 6 then return end
r.CFrame = CFrame.new(dest + Vector3.new((math.random()-0.5)*0.3, 0, (math.random()-0.5)*0.3))
end
function UG.later(tr)
local my = ug.tok
task.delay(CFG.SurfaceTime, function() if ug.tok == my and ug.on then UG.hide(tr) end end)
end
function UG.run(target, fn)
local tr = root(target)
if not (CFG.UndergroundAttack and tr) then fn(); return end
UG.surface(tr); fn(); UG.later(tr)
end
end
do
local mouse, mouseHooked, conn1, conn2
function Guide.active()
local now = os.clock()
return Guide.on and (CFG.AimOn or (CFG.GuideScript and now < Guide.winScript) or (CFG.GuideManual and now < Guide.winManual))
end
function Guide.point(c)
local rt = root(c)
local part = (CFG.AimPart == "head" and c:FindFirstChild("Head")) or rt
if not (part and part:IsA("BasePart")) then part = rt end
if not part then return nil end
local me = root()
local travel = (CFG.AimProj > 0 and me) and ((part.Position - me.Position).Magnitude / CFG.AimProj) or 0
local vel = rt and rt.AssemblyLinearVelocity or Vector3.zero
return part, part.Position + vel * (CFG.GuideLead + travel)
end
function Guide.find()
local r = root(); if not r then return nil end
local cam = Workspace.CurrentCamera
local q = normName(CFG.AimName or "")
local function passes(c, tr)
if cam and CFG.AimFov > 0 then
local dir = tr.Position - cam.CFrame.Position
if dir.Magnitude > 0.1 and math.deg(math.acos(math.clamp(cam.CFrame.LookVector:Dot(dir.Unit), -1, 1))) > CFG.AimFov / 2 then return false end
end
if cam and CFG.AimVisible then
local ok, hit = pcall(function()
local rp = RaycastParams.new()
rp.FilterType = Enum.RaycastFilterType.Exclude
rp.FilterDescendantsInstances = { LP.Character }
return Workspace:Raycast(cam.CFrame.Position, tr.Position - cam.CFrame.Position, rp)
end)
if ok and hit and not hit.Instance:IsDescendantOf(c) then return false end
end
return true
end
local st = Guide.stick
local _rst = st and root(st)
if q == "" and CFG.AimSticky and st and st.Parent and alive(st) and _rst
and (_rst.Position - r.Position).Magnitude <= CFG.GuideRange and passes(st, _rst) then
return st
end
local best, bs
for _, p in ipairs(Players:GetPlayers()) do
local c = p.Character
local tr = c and root(c)
if p ~= LP and tr and alive(c) then
local d = (tr.Position - r.Position).Magnitude
local sc
if q == "" then
if d <= CFG.GuideRange and passes(c, tr) then sc = -d end
else
local a, b = normName(p.Name), normName(p.DisplayName)
if a == q or b == q then sc = 3
elseif string.find(a, q, 1, true) or string.find(b, q, 1, true) then sc = 2
else
local f = math.max(smartScore(p.Name, { CFG.AimName }), smartScore(p.DisplayName, { CFG.AimName }))
if f >= CFG.FuzzyMin then sc = f end
end
end
if sc and (not bs or sc > bs) then best, bs = c, sc end
end
end
Guide.stick = best
return best
end
function Guide.pick()
local now = os.clock()
if now - Guide.tAt < 0.1 then return Guide.t end
Guide.tAt = now
local r, cam = root(), Workspace.CurrentCamera
if not (r and cam) then Guide.t = nil; return nil end
if CFG.AimOn then
local t = Guide.find()
Guide.t = t
local part, aimAt
if t then part, aimAt = Guide.point(t) end
Guide.aim, Guide.part = aimAt, part
return t
end
if now < Guide.winScript and Guide.force and alive(Guide.force) and root(Guide.force) then Guide.t = Guide.force; return Guide.t end
local best, bs
local look = cam.CFrame.LookVector
local function consider(m)
local tr = root(m)
if not tr or m == LP.Character then return end
local off = tr.Position - r.Position
local d = off.Magnitude
if d > CFG.GuideRange or d < 0.1 then return end
local sc = (CFG.GuidePick == "near") and d or ((1 - look:Dot(off.Unit)) * 100 + d * 0.01)
if not bs or sc < bs then best, bs = m, sc end
end
for _, m in ipairs(enemies(true)) do consider(m) end
for _, m in ipairs(enemies(false)) do consider(m) end
Guide.t = best
local tr = best and root(best)
if tr then
Guide.aim = tr.Position + tr.AssemblyLinearVelocity * CFG.GuideLead
Guide.part = tr
else Guide.aim, Guide.part = nil, nil end
return best
end
function Guide.inWindow(rem)
local now = os.clock()
return now < Guide.winManual or now < Guide.winScript or (CFG.AttackRemote ~= nil and rem == CFG.AttackRemote)
end
function Guide.rewrite(args)
local t = Guide.pick()
local tr, r = t and root(t), root()
if not (tr and r) then return false end
-- anti-detect: hit chance (miss some shots to look human)
local hitChance = CFG.HitChance or 92
if math.random(100) > hitChance then return false end
-- FOV cone check: ignore targets outside FOV angle
local fovLimit = CFG.AimFOV or 120
local cam = Workspace.CurrentCamera
if cam then
local toTarget = (tr.Position - cam.CFrame.Position).Unit
local look = cam.CFrame.LookVector
local angle = math.deg(math.acos(math.clamp(look:Dot(toTarget), -1, 1)))
if angle > fovLimit / 2 then return false end
end
-- velocity prediction: lead target based on distance and speed
local leadTime = (CFG.GuideLead or 0.1) + (tr.Position - r.Position).Magnitude * 0.001
local aim = (CFG.AimOn and Guide.aim) or (tr.Position + (tr.AssemblyLinearVelocity or Vector3.zero) * leadTime)
local changed = false
for i = 1, args.n do
local v, ty = args[i], typeof(args[i])
if ty == "Vector3" then
args[i] = (v.Magnitude <= 2) and (aim - r.Position).Unit or aim; changed = true
elseif ty == "CFrame" then
args[i] = ((v.Position - r.Position).Magnitude < 15) and CFrame.lookAt(v.Position, aim) or CFrame.new(aim); changed = true
elseif ty == "Instance" then
if v:IsA("BasePart") and not (LP.Character and v:IsDescendantOf(LP.Character)) and not v:IsDescendantOf(LP.Backpack) then
args[i] = (CFG.AimOn and Guide.part) or tr; changed = true
elseif v:IsA("Model") and v ~= LP.Character and v:FindFirstChildOfClass("Humanoid") then
args[i] = t; changed = true
end
end
end
return changed
end
local function installMouse()
if mouseHooked or not (hookmetamethod and newcclosure) then return end
local ok, m = pcall(function() return LP:GetMouse() end)
if not ok then return end
mouse, mouseHooked = m, true
local oldIdx
oldIdx = hookmetamethod(game, "__index", newcclosure(function(self, k)
if not (checkcaller and checkcaller()) then
if self == mouse and Guide.on and CFG.GuideMouse and Guide.aim and (k == "Hit" or k == "Target")
and Guide.active() then
if k == "Hit" then return CFrame.new(Guide.aim) end
return Guide.part
end
-- hide abnormal velocity from anticheat scans
if typeof(self) == "Instance" and self:IsA("BasePart") and (k == "AssemblyLinearVelocity" or k == "Velocity") then
local v = oldIdx(self, k)
if v.Magnitude > 55 then
-- clamp to ~50 studs/s direction preserved (not reduce to near-zero)
local scale = 50 / v.Magnitude
return Vector3.new(v.X * scale, math.clamp(v.Y * scale, -20, 20), v.Z * scale)
end
end
-- spoof Humanoid properties to default values
if typeof(self) == "Instance" and self:IsA("Humanoid") then
if k == "WalkSpeed" then local v = oldIdx(self, k); if v > 18 then return 16 end end
if k == "JumpPower" or k == "JumpHeight" then local v = oldIdx(self, k); if v > 55 then return 50 end end
if k == "AutoRotate" then return true end
if k == "PlatformStand" then local v = oldIdx(self, k); if v == true then return false end; return v end
if k == "FloorMaterial" then local v = oldIdx(self, k); if v == Enum.Material.Air then return Enum.Material.Grass end; return v end
if k == "MoveDirection" then return oldIdx(self, k) end
if k == "SeatPart" or k == "Sit" then return oldIdx(self, k) end
-- anti-detect: spoof FreeFalling state when flying
if k == "FreeFalling" then return false end
if k == "FallingDown" then return false end
end
-- hide fly BodyMovers from property reads
if typeof(self) == "Instance" and (self:IsA(_BV) or self:IsA(_BG) or self:IsA(_BP)) then
if k == "Parent" then return nil end
if k == "Name" then return "OriginalWeld" end
end
-- spoof HumanoidRootPart state + CFrame velocity checks
if typeof(self) == "Instance" and self:IsA("BasePart") then
if k == "Anchored" and self.Name == "HumanoidRootPart" then return false end
if k == "AssemblyAngularVelocity" and self.Name == "HumanoidRootPart" then
local v = oldIdx(self, k)
if v.Magnitude > 10 then
local scale = 8 / v.Magnitude
return Vector3.new(v.X * scale, v.Y * scale, v.Z * scale)
end
end
if k == "CanCollide" and self.Name == "HumanoidRootPart" then return true end
-- anti-detect: spoof NetworkOwnership check
if k == "ReceiveAge" then return 0 end
end
-- anti-detect: spoof script-related memory detection
if typeof(self) == "Instance" and self:IsA("Stats") then
if k == "DataSendKbps" or k == "DataReceiveKbps" or k == "HeartbeatTimeMs" or k == "PhysicsStepTimeMs" then
return oldIdx(self, k)
end
end
end
return oldIdx(self, k)
end))
end
def { id = "guide", label = "Ataques teleguiados (jutsus e golpes)", every = 0.1,
start = function()
Guide.on = true
ensureHook()
pcall(installMouse)
conn1 = UIS.InputBegan:Connect(function(i)
if os.clock() < Guide.scriptUntil then return end
local hit = (i.UserInputType == Enum.UserInputType.MouseButton1)
if not hit and i.UserInputType == Enum.UserInputType.Keyboard then
for _, k in ipairs(CFG.JutsuKeys) do if i.KeyCode.Name == (Z.DIGITS[k] or string.upper(k)) then hit = true end end
if CFG.ModeKey and i.KeyCode.Name == string.upper(CFG.ModeKey) then hit = true end
end
if hit then Guide.winManual = os.clock() + 0.7 end
end)
conn2 = RS.RenderStepped:Connect(function()
if (CFG.GuideCamera or CFG.AimOn) and Guide.active() and Guide.aim then
local cam = Workspace.CurrentCamera
if cam then
local want = CFrame.lookAt(cam.CFrame.Position, Guide.aim)
-- Lerp suave sempre quando AimOn (anti-detect: câmera sem mouse é detectável)
local lerpSpeed = CFG.AimOn and math.clamp(1 - (CFG.AimSmooth > 0 and CFG.AimSmooth or 0.75), 0.05, 0.3) or 1
cam.CFrame = cam.CFrame:Lerp(want, lerpSpeed + math.random() * 0.02)
end
end
end)
end,
stop = function()
Guide.on = false
if conn1 then conn1:Disconnect(); conn1 = nil end
if conn2 then conn2:Disconnect(); conn2 = nil end
end,
step = function() if Guide.active() or os.clock() < Guide.winManual + 1 then Guide.tAt = 0; Guide.pick() end end }
end
function Z.nameCats()
local R, c = CFG.Resources, {}
local function add(label, term, pats) if term then c[#c + 1] = { label = label, term = term, pats = pats } end end
add("wood", R.wood[1], R.wood); add("stone", R.stone[1], R.stone); add("bone", R.bone[1], R.bone)
add("rope", R.rope[1], R.rope); add("cloth", R.cloth[1], R.cloth)
add("bolsa de olhos", CFG.EyeBagPattern and CFG.EyeBagPattern[1], CFG.EyeBagPattern)
for _, e in ipairs({ "rinnegan", "mangekyo", "sharingan" }) do add("olho " .. e, e, { e }) end
for _, e in ipairs(CFG.PvpLoot) do add("pvp " .. e, e, { e }) end
add("vila", CFG.VillagePatterns[1], CFG.VillagePatterns)
for k, t in pairs(CFG.BossTargets) do add("boss " .. k, t.boss[1], t.boss); add("drop " .. k, t.drop[1], t.drop) end
table.sort(c, function(a, b) return a.label < b.label end)
return c
end
function Z.universe()
local names, seen = {}, {}
local function add(n) if n and n ~= "" and #n <= 60 and not seen[n] then seen[n] = true; names[#names + 1] = n end end
for _, d in ipairs(Workspace:GetDescendants()) do
if #names >= 6000 then break end
if (d:IsA("Tool") or d:IsA("Model") or d:IsA("BasePart")) and not Players:GetPlayerFromCharacter(d) then add(d.Name) end
end
for _, e in ipairs(interactables()) do add(e.label); add(e.inst.Parent and e.inst.Parent.Name) end
for _, c in ipairs({ LP.Backpack, LP.Character }) do
if c then for _, t in ipairs(c:GetChildren()) do add(t.Name) end end
end
return names
end
function Z.topNames(names, pats)
local list = {}
for _, n in ipairs(names) do
local sc = smartScore(n, pats)
if sc >= 0.5 then list[#list + 1] = { n, sc } end
end
table.sort(list, function(a, b) return a[2] > b[2] end)
return list
end
function Z.analyzeNames(adopt)
local names, lines, adopted = Z.universe(), {}, 0
for _, cat in ipairs(Z.nameCats()) do
local list = Z.topNames(names, cat.pats)
local parts = {}
for i = 1, math.min(3, #list) do parts[i] = string.format("%s (%.2f)", list[i][1], list[i][2]) end
local best = list[1]
local tag = ""
if adopt and best and best[2] < 0.9 and best[2] >= 0.6 then
CFG.Learned[#CFG.Learned + 1] = { cat.term, best[1] }; adopted += 1; tag = "  << ADOTADO"
end
lines[#lines + 1] = cat.label .. ": " .. (#parts > 0 and table.concat(parts, "; ") or "nada") .. tag
end
if adopt and adopted > 0 then bumpNames() end
local txt = table.concat(lines, "\n")
if setclipboard then pcall(setclipboard, txt) end
note(adopt and (adopted .. " nome(s) adotado(s)") or "Analise de nomes pronta (clipboard)")
end
Z.learnCatI = 1
function Z.learnCatLabel() local c = Z.nameCats(); return c[((Z.learnCatI - 1) % #c) + 1] end
function Z.learnNear()
local cat = Z.learnCatLabel()
local r = root(); if not r then return end
local name, tool = nil, LP.Character and LP.Character:FindFirstChildOfClass("Tool")
if tool then name = tool.Name
else
local bd = 25
for _, e in ipairs(interactables()) do
local cf = e.inst.Parent and posOf(e.inst)
if cf then
local d = (cf.Position - r.Position).Magnitude
if d < bd then bd = d; name = (e.inst.Parent and e.inst.Parent.Name) or e.label end
end
end
for _, d in ipairs(toolDrops()) do
local h = d:FindFirstChild("Handle") or d:FindFirstChildWhichIsA("BasePart")
if h and (h.Position - r.Position).Magnitude < bd then bd = (h.Position - r.Position).Magnitude; name = d.Name end
end
end
if not name then note("nada na mao nem a 25 studs"); return end
CFG.Learned[#CFG.Learned + 1] = { cat.term, name }; bumpNames()
note(cat.label .. " <- " .. name)
end
function Z.forgetNames() CFG.Learned = {}; bumpNames(); note("nomes aprendidos apagados") end
function Z.learnBag(secs)
if not ensureHook() then return end
learnData = {}; learnLast = nil; learning = true
note("Gravando craft da bolsa: fabrique a bolsa UMA vez (" .. secs .. "s)")
task.spawn(function()
task.wait(secs)
learning = false
if not learnLast then note("Nenhuma acao capturada"); return end
bag.r, bag.args = learnLast.r, learnLast.args
note("Craft da bolsa gravado: " .. bag.r.Name)
end)
end
def { id = "macro", label = "Repetir acao gravada", every = 1,
gate = function()
if not macro.r then return "grave uma acao primeiro (botao Gravar acao)" end
return nil
end,
step = function()
if macro.r and macro.r.Parent then pcall(function() macro.r:FireServer(table.unpack(macro.args, 1, macro.args.n)) end) end
end }
Z.AGE_P = { "age", "idade", "player age", "character age", "char age", "anos" }
Z.GENE_P = { "gene", "family", "clan", "bloodline", "kekkei genkai" }
function Z.agePrimaryName(k)
local n = string.lower(k)
if n == "age" or n == "idade" then return true end
if #n > 14 or not string.find(n, "age$") then return false end
for _, bad in ipairs({ "image", "page", "stage", "damage", "message", "usage", "storage", "village", "voyage", "garage", "average" }) do
if string.find(n, bad, 1, true) then return false end
end
return true
end
function Z.autodetect()
local cands: { any } = {}
local JOB_P = { "job", "trabalho", "profession", "profissao", "occupation", "ocupacao" }
local function consider(name, val, label, getter, attr)
local sa = math.max(smartScore(name, Z.AGE_P), Z.agePrimaryName(name) and 0.9 or 0)
local sg = smartScore(name, Z.GENE_P)
local sj = smartScore(name, JOB_P)
if sj >= 0.9 and type(val) == "string" then cands[#cands + 1] = { "job", sj - #name * 0.001, label, getter, name, attr } end
local sc = smartScore(name, { "chakra" })
if sc >= 0.9 and type(val) == "number" then
local isMax = string.find(string.lower(name), "max", 1, true) ~= nil
cands[#cands + 1] = { isMax and "cmax" or "cur", sc - #name * 0.001, label, getter, name, attr }
end
if sa >= 0.9 and type(val) == "number" then cands[#cands + 1] = { "age", sa + (val > 0 and 0.05 or 0), label, getter, name, attr } end
if sg >= 0.9 and (type(val) == "string" or type(val) == "number") then cands[#cands + 1] = { "gene", sg + (type(val) == "string" and 0.05 or 0), label, getter, name, attr } end
end
local sources = { LP }
if LP.Character then sources[#sources + 1] = LP.Character end
for _, o in ipairs(sources) do
for k, v in pairs(o:GetAttributes()) do
consider(k, v, "atributo " .. k .. " = " .. tostring(v), function() return o:GetAttribute(k) end, k)
end
end
for _, d in ipairs(LP:GetDescendants()) do
if d:IsA("ValueBase") then
consider(d.Name, d.Value, "Value " .. d:GetFullName() .. " = " .. tostring(d.Value), function() return d.Value end)
end
end
local best = {}
for _, c in ipairs(cands) do if c[1] and (not best[c[1]] or c[2] > best[c[1]][2]) then best[c[1]] = c end end
local msgs = {}
local a, g = best.age, best.gene
if best.job and not CFG.JobReader then CFG.JobReader = best.job[4]; msgs[#msgs + 1] = "trabalho atual: " .. best.job[3] end
if best.cur and not CFG.ChakraReader then
local cg, mg = best.cur[4], best.cmax and best.cmax[4]
CFG.ChakraReader = function() return cg(), mg and mg() or nil end
msgs[#msgs + 1] = "chakra: " .. best.cur[3] .. (best.cmax and (" / max: " .. best.cmax[3]) or " (sem maximo: estimo pelo maior valor visto)")
end
if a and not CFG.AgeAttribute and not CFG.AgeResolver then
if a[6] then CFG.AgeAttribute = a[6] else
local nm = a[5]
CFG.AgeResolver = function(p) local x = p:FindFirstChild(nm, true); return x and x.Value end
end
msgs[#msgs + 1] = "idade: " .. a[3]
end
if g and not CFG.GeneReader then CFG.GeneReader = g[4]; msgs[#msgs + 1] = "familia/gene: " .. g[3] end
if #msgs == 0 then note("Nada novo achado em atributos/Values (veja o Dump: textos da GUI)"); return end
-- autodetect log removed for stealth
note(#msgs .. " achado(s): " .. msgs[1])
refreshUI()
end
Z.HttpService = game:GetService("HttpService")
Z.CFG_FILE = "." .. string.sub(tostring(game.PlaceId), 1, 6) .. "_d.json"
Z.PERSIST = { "Range", "PvpRange", "FlySpeed", "WalkSpeed", "JumpPower", "MinTomoe", "SmoothTP", "TPSpeed",
"TargetMode", "WantedGenes", "SpawnVillage", "GeneRare", "GeneStopRare", "GeneOpenKey", "GeneSettle", "GeneMax", "ModeEvery", "EyeCycle", "WeaponPattern", "SkipTeam", "FarmCooldown", "AgeAttribute", "StealthRadius", "StealthResume", "StealthFlee", "AttackInterval", "RetreatBelow", "ESPMaxDist", "VacuumRadius", "Theme", "FuzzyMin", "UndergroundAttack", "AttackDepth", "SurfaceTime", "GuideScript", "GuideManual", "GuideMouse", "GuideArgs", "GuideCamera", "GuidePick", "GuideRange", "GuideLead", "RetreatBelow", "RetreatResume", "AimCamera", "AutoRelax", "JobNames", "JobActs", "JobFor", "AutoJob", "TestStatus", "HuntEyes", "JutsuSpam", "ChakraLow", "ChakraResume", "ChargeKey", "Learned", "Goals", "TargetAge", "HideDepth", "StealthMode", "EyeBagPattern", "UIScale", "JutsuKeys", "MacroInterval", "UseMode", "EyeNear", "EyePick", "EspMinTomoe", "AimName", "BossAlert", "BossHeur", "BossMinHP", "AimPart", "AimSmooth", "AimFov", "AimVisible", "AimProj", "AimSticky", "Advanced", "EyeEspDist", "EyeEspHL", "EyeEspAlert", "EyeKinds", "SafeFlySpeed", "GeneMethod",
"BossHover", "HoverH", "TPKillRange", "DashMult", "FarmWood", "FarmStone", "FarmBone", "FarmWait", "JobStationPos", "DropStick", "DropRock", "DropBone", "CowNames", "HunterWords", "NodeWood", "NodeStone", "LegacyAway", "AwayDist" }
function Z.saveCfg()
if not writefile then note("executor sem writefile"); return end
local t = {}
for _, k in ipairs(Z.PERSIST) do t[k] = CFG[k] end
t.Ignore = {}
for n in pairs(CFG.Ignore) do t.Ignore[#t.Ignore + 1] = n end
local ok, e = pcall(function() writefile(Z.CFG_FILE, Z.HttpService:JSONEncode(t)) end)
note(ok and "Config salva" or ("Erro ao salvar: " .. tostring(e)))
end
function Z.loadCfg(quiet)
if not (isfile and readfile and isfile(Z.CFG_FILE)) then if not quiet then note("sem arquivo de config") end return end
local ok, t = pcall(function() return Z.HttpService:JSONDecode(readfile(Z.CFG_FILE)) end)
if not ok or type(t) ~= "table" then note("config invalida"); return end
for _, k in ipairs(Z.PERSIST) do if t[k] ~= nil then CFG[k] = t[k] end end
bumpNames()
CFG.Ignore = {}
for _, n in ipairs(t.Ignore or {}) do CFG.Ignore[n] = true end
if not quiet then note("Config carregada (reabra o painel para atualizar sliders)") end
end
local scanVillages, pinVillage
do
local vcache, vpins = nil, {}
local BUILD_P = { "house", "home", "casa", "hut", "cabana", "tower", "torre", "wall", "muralha", "gate", "portao", "shop", "loja",
"building", "predio", "temple", "templo", "dojo", "academy", "academia", "market", "mercado", "tent", "tenda", "inn", "hospital" }
local function merge(list, dist)
local out = {}
for _, v in ipairs(list) do
local dup = false
for _, o in ipairs(out) do if (o.cf.Position - v.cf.Position).Magnitude < dist then dup = true; break end end
if not dup then out[#out + 1] = v end
end
return out
end
local function byName()
local out, seen = {}, {}
for _, d in ipairs(Workspace:GetDescendants()) do
if (d:IsA("Model") or d:IsA("BasePart")) and smartScore(d.Name, CFG.VillagePatterns) >= 0.9
and not Players:GetPlayerFromCharacter(d) and not (d:IsA("Model") and d:FindFirstChildOfClass("Humanoid")) then
local skip, a = false, d.Parent
while a and a ~= Workspace do if seen[a] then skip = true; break end; a = a.Parent end
if not skip then
seen[d] = true
out[#out + 1] = { name = d:GetFullName():gsub("^Workspace%.", ""), cf = d:IsA("Model") and d:GetPivot() or d.CFrame }
if #out >= 60 then break end
end
end
end
return out
end
local function spawns()
local out = {}
for _, d in ipairs(Workspace:GetDescendants()) do
if d:IsA("SpawnLocation") then
out[#out + 1] = { name = "(spawn) " .. d:GetFullName():gsub("^Workspace%.", ""), cf = d.CFrame }
if #out >= 40 then break end
end
end
return out
end
local function clusters()
local CELL, cells, n = 120, {}, 0
for _, d in ipairs(Workspace:GetDescendants()) do
n += 1
if n > 80000 then break end
if n % 5000 == 0 then task.wait() end
if d:IsA("BasePart") and d.Anchored and d.Transparency < 0.95 and d.Size.Magnitude < 150 and not d:IsA("Terrain") then
local par = d.Parent
if not (par and par:IsA("Model") and par:FindFirstChildOfClass("Humanoid")) then
local pos = d.Position
local top = (par and par ~= Workspace) and par.Name or d.Name
local w = (smartScore(top, BUILD_P) >= 0.9 or smartScore(d.Name, BUILD_P) >= 0.9) and 4 or 1
if d:IsA("SpawnLocation") then w = 40 end
local cx, cz = math.floor(pos.X / CELL), math.floor(pos.Z / CELL)
local key = cx * 100003 + cz
local c = cells[key]
if not c then c = { cx = cx, cz = cz, w = 0, sx = 0, sy = 0, sz = 0, nm = {} }; cells[key] = c end
c.w += w; c.sx += pos.X * w; c.sy += pos.Y * w; c.sz += pos.Z * w
c.nm[top] = (c.nm[top] or 0) + 1
end
end
end
local seen, groups = {}, {}
for key, c in pairs(cells) do
if c.w >= 6 and not seen[key] then
local g = { w = 0, sx = 0, sy = 0, sz = 0, nm = {} }
local stack = { c }
seen[key] = true
while #stack > 0 do
local cur = table.remove(stack)
g.w += cur.w; g.sx += cur.sx; g.sy += cur.sy; g.sz += cur.sz
for nk, v in pairs(cur.nm) do g.nm[nk] = (g.nm[nk] or 0) + v end
for dx = -1, 1 do
for dz = -1, 1 do
local k2 = (cur.cx + dx) * 100003 + (cur.cz + dz)
local nb = cells[k2]
if nb and nb.w >= 6 and not seen[k2] then seen[k2] = true; stack[#stack + 1] = nb end
end
end
end
groups[#groups + 1] = g
end
end
table.sort(groups, function(a, b) return a.w > b.w end)
local out = {}
for _, g in ipairs(groups) do
local center = Vector3.new(g.sx / g.w, g.sy / g.w, g.sz / g.w)
local far = true
for _, o in ipairs(out) do if (o.cf.Position - center).Magnitude < 400 then far = false; break end end
if far then
local bn, bc = nil, 0
for nk, v in pairs(g.nm) do if v > bc and nk ~= "Part" and nk ~= "Model" then bn, bc = nk, v end end
out[#out + 1] = { name = "Vila " .. (#out + 1) .. " (aprox: " .. tostring(bn or "?") .. ")", cf = CFrame.new(center.X, center.Y + 12, center.Z) }
if #out >= 4 then break end
end
end
return out
end
local TH_P = { "town hall", "townhall", "city hall", "village hall", "prefeitura", "hall", "hokage", "mizukage", "raikage", "kazekage",
"tsuchikage", "kage office", "kage tower", "kage building" }
local function labelOf(cand)
local best, generic
local n = 0
for _, d in ipairs(cand:GetDescendants()) do
n += 1; if n > 300 then break end
if (d:IsA("TextLabel") or d:IsA("TextButton")) and d.Text ~= "" and #d.Text < 60 then
local t = string.gsub(d.Text, "<[^>]->", "")
if #t >= 3 then
if smartScore(t, TH_P) >= 0.9 and #t < 14 then generic = generic or t
elseif not best or #t > #best then best = t end
end
end
end
return best or generic
end
local function townHalls()
local out, seen, n = {}, {}, 0
for _, d in ipairs(Workspace:GetDescendants()) do
n += 1
if n > 90000 then break end
if n % 6000 == 0 then task.wait() end
local cand, sc
if d:IsA("Model") or d:IsA("BasePart") then
local s1 = smartScore(d.Name, TH_P)
if s1 >= 0.9 and not Players:GetPlayerFromCharacter(d) and not (d:IsA("Model") and d:FindFirstChildOfClass("Humanoid")) then cand, sc = d, s1 end
elseif d:IsA("TextLabel") and d.Text ~= "" and #d.Text < 60 and smartScore(d.Text, TH_P) >= 0.9 then
local g = d:FindFirstAncestorWhichIsA("BillboardGui") or d:FindFirstAncestorWhichIsA("SurfaceGui")
local a = g and (g.Adornee or g.Parent)
if a and a:IsA("Attachment") then a = a.Parent end
if a and (a:IsA("BasePart") or a:IsA("Model")) then cand, sc = a, 0.95 end
end
if cand and not seen[cand] then
local skip, a = false, cand.Parent
while a and a ~= Workspace do if seen[a] then skip = true; break end; a = a.Parent end
if not skip then
seen[cand] = true
local lab = labelOf(cand)
local path = string.gsub(cand:GetFullName(), "^Workspace%.", "")
out[#out + 1] = { name = lab or path, cf = cand:IsA("Model") and cand:GetPivot() or cand.CFrame, lab = lab ~= nil, sc = sc }
if #out >= 40 then break end
end
end
end
table.sort(out, function(a, b)
if a.lab ~= b.lab then return a.lab end
return a.sc > b.sc
end)
local pick = {}
for _, v in ipairs(out) do
local far = true
for _, o in ipairs(pick) do if (o.cf.Position - v.cf.Position).Magnitude < 250 then far = false; break end end
if far then pick[#pick + 1] = v; if #pick >= 4 then break end end
end
return pick
end
local function safely(fn)
local ok, r = pcall(fn)
return (ok and type(r) == "table") and r or {}
end
local function playerVillages()
local g = {}
for _, p in ipairs(Players:GetPlayers()) do
local r = root(p.Character)
if r then
local oh = HUD.overhead(p)
if oh and oh.village and #oh.village < 30 and normName(oh.village) ~= "" then
local e = g[oh.village]
if not e then e = { n = 0, sum = Vector3.zero, pts = {} }; g[oh.village] = e end
e.n += 1; e.sum += r.Position; e.pts[#e.pts + 1] = r.Position
end
end
end
return g
end
local function inHum(d)
local m = d:FindFirstAncestorWhichIsA("Model")
while m do
if m:FindFirstChildOfClass("Humanoid") then return true end
m = m.Parent and m.Parent:FindFirstAncestorWhichIsA("Model") or nil
end
return false
end
local function byBillboard()
local known = {}
for _, n in ipairs(Spawn.names) do known[normName(n)] = true end
for k in pairs(safely(playerVillages)) do known[normName(k)] = true end
local cands, n = {}, 0
for _, d in ipairs(Workspace:GetDescendants()) do
n += 1
if n > 90000 then break end
if n % 6000 == 0 then task.wait() end
if d:IsA("TextLabel") and d.Text ~= "" and #d.Text <= 24 then
local g = d:FindFirstAncestorWhichIsA("BillboardGui") or d:FindFirstAncestorWhichIsA("SurfaceGui")
if g then
local t = HUD.clean(d.Text)
local nn = normName(t)
if nn ~= "" and not string.match(nn, "^%d+$") and not inHum(d) then
local a = g.Adornee or g.Parent
if a and a:IsA("Attachment") then a = a.Parent end
if a and (a:IsA("BasePart") or a:IsA("Model")) then
local sc = known[nn] and 100 or 0
local m = a:IsA("Model") and a or a:FindFirstAncestorWhichIsA("Model")
if m then
local ok, ext = pcall(function() return m:GetExtentsSize().Magnitude end)
if ok and ext >= 25 then sc += 3 end
local o = m
for _ = 1, 4 do
if o and o ~= Workspace then
if smartScore(o.Name, TH_P) >= 0.9 then sc += 2; break end
o = o.Parent
end
end
end
if sc >= 3 then
cands[#cands + 1] = { name = t, cf = a:IsA("Model") and a:GetPivot() or a.CFrame, lab = true, sc = sc }
end
end
end
end
end
end
table.sort(cands, function(x, y) return x.sc > y.sc end)
local pick = {}
for _, v in ipairs(cands) do
local far = true
for _, o in ipairs(pick) do
if (o.cf.Position - v.cf.Position).Magnitude < 250 or normName(o.name) == normName(v.name) then far = false; break end
end
if far then pick[#pick + 1] = v; if #pick >= 4 then break end end
end
return pick
end
local function applyNames(list)
local known, seen = {}, {}
for _, n in ipairs(Spawn.names) do
if not seen[normName(n)] then seen[normName(n)] = true; known[#known + 1] = n end
end
local pv = safely(playerVillages) or {}
for k in pairs(pv) do
if not seen[normName(k)] then seen[normName(k)] = true; known[#known + 1] = k end
end
local used = {}
for _, v in ipairs(list) do v.named = false end
for _, v in ipairs(list) do
local bi, bs = nil, 0
for i, n in ipairs(known) do
if not used[i] then local sc = smartScore(v.name, { n }); if sc > bs then bi, bs = i, sc end end
end
if bi and bs >= 0.85 then v.name = known[bi]; used[bi] = true; v.named = true end
end
for _, v in ipairs(list) do
if not v.named then
local bi, bd = nil, 450
for i, n in ipairs(known) do
local e = pv[n]
if e and not used[i] then
for _, pt in ipairs(e.pts) do
local d = (pt - v.cf.Position).Magnitude
if d < bd then bi, bd = i, d end
end
end
end
if bi then v.name = known[bi]; used[bi] = true; v.named = true end
end
end
local free, rest = {}, {}
for i, n in ipairs(known) do if not used[i] then free[#free + 1] = i end end
for _, v in ipairs(list) do if not v.named then rest[#rest + 1] = v end end
if #free == 1 and #rest == 1 then rest[1].name = known[free[1]]; rest[1].named = true; used[free[1]] = true end
for _, i in ipairs(free) do
local n = known[i]
local e = pv[n]
if e and not used[i] and #list < 4 then
list[#list + 1] = { name = n, cf = CFrame.new(e.sum / e.n), named = true, approx = true }
end
end
for _, v in ipairs(list) do v.kage = Spawn.kages[v.name] end
end
function scanVillages(force)
if CFG.Villages then return CFG.Villages, "manual (CFG.Villages)" end
if force or Spawn.dirty or not vcache or vcache.job ~= game.JobId then
Spawn.dirty = false
local list, how = safely(byBillboard), "nome em cima da prefeitura"
local nb = #list
if nb < 4 then
for _, v in ipairs(safely(townHalls)) do
if #list >= 4 then break end
local far = true
for _, o in ipairs(list) do if (o.cf.Position - v.cf.Position).Magnitude < 250 then far = false; break end end
if far then list[#list + 1] = v end
end
how = nb == 0 and "prefeituras" or (#list > nb and "nome em cima + prefeituras" or how)
end
if #list ~= 4 then
local base, h2 = merge(safely(byName), 250), "nomes"
if #base ~= 4 then
local sp = merge(safely(spawns), 250)
if #sp == 4 then base, h2 = sp, "spawns"
else
local cl = safely(clusters)
if #cl >= 1 then
for _, c in ipairs(cl) do
for _, v in ipairs(base) do
if (v.cf.Position - c.cf.Position).Magnitude < 300 then c.name = v.name; break end
end
end
base, h2 = cl, "agrupamento"
end
end
end
if #list == 0 then list, how = base, h2
else
for _, v in ipairs(base) do
if #list >= 4 then break end
local far = true
for _, o in ipairs(list) do if (o.cf.Position - v.cf.Position).Magnitude < 300 then far = false; break end end
if far then list[#list + 1] = v end
end
how = "prefeituras + " .. h2
end
end
vcache = { job = game.JobId, list = list, how = how }
end
safely(function() applyNames(vcache.list) end)
local out = {}
for _, v in ipairs(vcache.list) do out[#out + 1] = v end
for _, v in ipairs(vpins) do out[#out + 1] = v end
return out, vcache.how .. (#vpins > 0 and (" + " .. #vpins .. " fixada(s)") or "")
end
function pinVillage(clear)
if clear then vpins = {}; return end
local r = root(); if not r then return end
vpins[#vpins + 1] = { name = "(fixada " .. (#vpins + 1) .. ")", cf = r.CFrame }
end
end
Z.loadCfg(true)
if CFG.TargetMode ~= "lowhp" then CFG.TargetMode = "smart" end
CFG.AttackDepth = math.max(CFG.AttackDepth or 0, 45) + math.random(0, 12)
CFG.HuntEyes = false; CFG.GuideManual = false; CFG.UndergroundAttack = false; CFG.GuideScript = true; CFG.GuideArgs = true; CFG.AimCamera = true; CFG.FlySpeed = math.min(CFG.FlySpeed or 45, 60)
local T = {
bg = Color3.fromRGB(6, 9, 7), panel = Color3.fromRGB(11, 18, 13), item = Color3.fromRGB(15, 26, 18),
hover = Color3.fromRGB(22, 46, 28), accent2 = Color3.fromRGB(0, 140, 62),
accent = Color3.fromRGB(0, 230, 100), on = Color3.fromRGB(0, 255, 120), off = Color3.fromRGB(38, 48, 41),
text = Color3.fromRGB(226, 255, 236), muted = Color3.fromRGB(105, 150, 118), bad = Color3.fromRGB(240, 80, 80),
}
local ui, refreshV = {}, nil
local setOpen
Z.THEMES = {
Doom = { Color3.fromRGB(0, 230, 100), Color3.fromRGB(0, 140, 62) },
Neon = { Color3.fromRGB(57, 255, 20), Color3.fromRGB(0, 190, 120) },
Toxico = { Color3.fromRGB(170, 255, 0), Color3.fromRGB(20, 160, 90) },
Esmeralda = { Color3.fromRGB(16, 210, 150), Color3.fromRGB(0, 120, 110) },
Sangue = { Color3.fromRGB(235, 60, 70), Color3.fromRGB(120, 20, 30) },
Sharingan = { Color3.fromRGB(255, 40, 40), Color3.fromRGB(160, 0, 0) },
Rinnegan = { Color3.fromRGB(180, 120, 255), Color3.fromRGB(90, 40, 160) },
Byakugan = { Color3.fromRGB(220, 230, 255), Color3.fromRGB(140, 150, 200) },
Ouro = { Color3.fromRGB(255, 200, 40), Color3.fromRGB(180, 120, 0) },
Gelo = { Color3.fromRGB(100, 200, 255), Color3.fromRGB(30, 100, 180) },
}
Z.THEME_ORDER = { "Doom", "Neon", "Toxico", "Esmeralda", "Sangue", "Sharingan", "Rinnegan", "Byakugan", "Ouro", "Gelo", "Sakura", "Susanoo", "Sage" }
local accents, accentFns = {}, {}
local function A(inst, prop, which)
accents[#accents + 1] = { inst = inst, prop = prop, which = which or "accent" }
return inst
end
local DESC = {
guide = "Jutsus e golpes miram no alvo na hora do disparo: mouse, camera e remotes (nao persegue depois que o golpe sai)",
eyewatch = "Avisa na tela quando um player tem Rinnegan/Mangekyo; com a caca ligada faz a bolsa, mata, pega o olho e volta",
fly = "Voo livre: WASD, Espaco sobe, Ctrl desce",
esp = "Nome, vida, distancia e idade dos players", kill = "Ataca o inimigo mais perto no raio",
farm_wood = "Quebra arvore (1 TP), pega so o bastao, espera e vai a proxima; meta na aba Farm",
farm_stone = "Quebra pedra (1 TP), pega so a pedra pequena, espera e vai a proxima",
farm_bone = "Vira cacador, vai as vacas (1 TP) e mata com jutsus/soco, espera e repete",
farm_rope = "Coleta corda", farm_cloth = "Coleta tecido", pvp = "Caca players e pega o loot filtrado",
boss = "Mata bosses e pega a espada que cair", eyes = "Pega olhos por prioridade; faz a bolsa antes",
eyelevel = "Liga o modo (E) em ciclos p/ upar o olho (TESTAR) ou usa CFG.EyeLevelStep", genes = "Morre, escolhe a vila, le o painel Eu e repete ate vir o gene; raros so avisam",
noclip = "Atravessa paredes", speed = "Walk speed e jump power ajustaveis", infjump = "Pula no ar sem limite",
fullbright = "Tira a escuridao do mapa", antiafk = "Evita kick por ficar parado",
esp_npc = "Marca NPCs e bosses",
autojutsu = "Aperta 1-4 e E (modo de todos os olhos + susanoo) na luta", stealth = "Player perto: pausa os autos e some embaixo da terra (os outros veem so isso), depois volta",
retreat = "Vida baixa: vai ao ponto seguro, pausa os autos e espera sair do combate (35s) p/ a cura natural",
antifall = "Volta ao chao se cair no void", vacuum = "Pega itens no raio sem teleportar",
esp_item = "Marca itens caidos no mapa", esp_eyes = "Marca olhos caidos com a prioridade",
macro = "Repete a acao que voce gravou",
legacy = "Esconde no subsolo ate a idade alvo; la vai ao ponto mais longe de players e foge de quem chegar perto",
}
local function mk(class, props, parent)
local o = Instance.new(class)
for k, v in pairs(props) do o[k] = v end
o.Parent = parent
return o
end
local function round(o, r) mk("UICorner", { CornerRadius = UDim.new(0, r or 8) }, o) end
function Z.layout(parent, pad) mk("UIListLayout", { Padding = UDim.new(0, pad or 4), SortOrder = Enum.SortOrder.LayoutOrder }, parent) end
local gui = doomGui("UI_" .. game:GetService("HttpService"):GenerateGUID(false):sub(1,8))
local main = mk("Frame", { Size = UDim2.fromOffset(380, 450), Position = UDim2.fromOffset(60, 80),
BackgroundColor3 = T.bg, BorderSizePixel = 0, Active = true }, gui)
round(main, 12)
do local shadow = mk("ImageLabel", { Size = UDim2.new(1, 24, 1, 24), Position = UDim2.fromOffset(-12, -12), BackgroundTransparency = 1, ImageTransparency = 0.6, Image = "rbxassetid://5554236805", ScaleType = Enum.ScaleType.Slice, SliceCenter = Rect.new(23, 23, 277, 277), ZIndex = -1 }, main) end
A(mk("UIStroke", { Color = T.accent, Thickness = 1.5, Transparency = 0.35 }, main), "Color")
Z.uiscale = mk("UIScale", { Scale = math.clamp(CFG.UIScale, 0.6, 1.4) }, main)
local function hover(btn, base)
btn.MouseEnter:Connect(function() TweenService:Create(btn, TweenInfo.new(0.1), { BackgroundColor3 = T.hover }):Play() end)
btn.MouseLeave:Connect(function() TweenService:Create(btn, TweenInfo.new(0.1), { BackgroundColor3 = base }):Play() end)
end
local title = mk("Frame", { Size = UDim2.new(1, 0, 0, 36), BackgroundColor3 = T.panel, BorderSizePixel = 0 }, main)
round(title, 12)
local grad = mk("UIGradient", { Color = ColorSequence.new(T.panel, T.accent2:Lerp(T.panel, 0.6)) }, title)
accentFns[#accentFns + 1] = function() grad.Color = ColorSequence.new(T.panel, T.accent2:Lerp(T.panel, 0.5)) end
mk("TextLabel", { Size = UDim2.new(1, -150, 1, 0), Position = UDim2.fromOffset(14, 0), BackgroundTransparency = 1,
Text = "⚡ DOOM V2", TextColor3 = T.accent, Font = Enum.Font.GothamBlack, TextSize = 18, TextStrokeTransparency = 0.7, TextStrokeColor3 = Color3.fromRGB(0,80,40),
TextXAlignment = Enum.TextXAlignment.Left }, title)
mk("TextLabel", { Size = UDim2.fromOffset(110, 36), Position = UDim2.fromOffset(92, 2), BackgroundTransparency = 1,
Text = "NINJA CIVILIZATION", TextColor3 = T.muted, Font = Enum.Font.GothamBold, TextSize = 10, TextXAlignment = Enum.TextXAlignment.Left }, title)
do
local ln = mk("Frame", { Size = UDim2.new(1, -24, 0, 2), Position = UDim2.fromOffset(12, 34), BackgroundColor3 = T.accent, BorderSizePixel = 0 }, title)
local lg = mk("UIGradient", { Color = ColorSequence.new(T.accent), Transparency = NumberSequence.new({ NumberSequenceKeypoint.new(0, 1), NumberSequenceKeypoint.new(0.5, 0), NumberSequenceKeypoint.new(1, 1) }), Offset = Vector2.new(-1, 0) }, ln)
accentFns[#accentFns + 1] = function() ln.BackgroundColor3 = T.accent end
task.spawn(function()
pcall(function() TweenService:Create(lg, TweenInfo.new(2.6, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut, -1, true), { Offset = Vector2.new(1, 0) }):Play() end)
end)
end
local dot = mk("Frame", { Size = UDim2.fromOffset(8, 8), Position = UDim2.new(1, -140, 0.5, -4),
BackgroundColor3 = T.on, BorderSizePixel = 0 }, title)
round(dot, 4)
Z.counter = mk("TextLabel", { Size = UDim2.fromOffset(60, 36), Position = UDim2.new(1, -130, 0, 0), BackgroundTransparency = 1,
Text = "0 on", TextColor3 = T.muted, Font = Enum.Font.GothamMedium, TextSize = 12 }, title)
local function isPress(i) return i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch end
do
function Z.isMove(i) return i.UserInputType == Enum.UserInputType.MouseMovement or i.UserInputType == Enum.UserInputType.Touch end
local mini = mk("TextButton", { Size = UDim2.fromOffset(40, 40), Position = UDim2.new(0, 8, 0.5, -20),
BackgroundColor3 = T.bg, Text = "⚡", TextColor3 = T.accent, Font = Enum.Font.GothamBlack, TextSize = 18,
BorderSizePixel = 0, Visible = false }, gui)
round(mini, 20)
A(mk("UIStroke", { Color = T.accent, Thickness = 2 }, mini), "Color")
task.spawn(function()
pcall(function()
TweenService:Create(mini, TweenInfo.new(1.2, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut, -1, true), { Size = UDim2.fromOffset(44, 44), Position = UDim2.new(0, 6, 0.5, -22) }):Play()
end)
end)
function setOpen(v) main.Visible = v; mini.Visible = not v end
mini.MouseButton1Click:Connect(function() setOpen(true) end)
local drag
title.InputBegan:Connect(function(i) if isPress(i) then drag = { start = i.Position, pos = main.Position } end end)
conns[#conns + 1] = UIS.InputChanged:Connect(function(i)
if drag and Z.isMove(i) then
local d = i.Position - drag.start
main.Position = UDim2.new(drag.pos.X.Scale, drag.pos.X.Offset + d.X, drag.pos.Y.Scale, drag.pos.Y.Offset + d.Y)
end
end)
conns[#conns + 1] = UIS.InputEnded:Connect(function(i) if isPress(i) then drag = nil end end)
local grip = mk("TextButton", { Size = UDim2.fromOffset(22, 22), Position = UDim2.new(1, -24, 1, -24), BackgroundTransparency = 1,
Text = "//", TextColor3 = T.muted, Font = Enum.Font.GothamBold, TextSize = 14, ZIndex = 20 }, main)
local rs
grip.InputBegan:Connect(function(i) if isPress(i) then rs = { start = i.Position, w = main.AbsoluteSize.X, h = main.AbsoluteSize.Y } end end)
conns[#conns + 1] = UIS.InputChanged:Connect(function(i)
if rs and Z.isMove(i) then
local sc = Z.uiscale and Z.uiscale.Scale or 1
local d = i.Position - rs.start
main.Size = UDim2.fromOffset(math.clamp(rs.w / sc + d.X / sc, 300, 640), math.clamp(rs.h / sc + d.Y / sc, 360, 760))
end
end)
conns[#conns + 1] = UIS.InputEnded:Connect(function(i) if isPress(i) then rs = nil end end)
end
conns[#conns + 1] = UIS.InputBegan:Connect(function(i, gp)
if gp then return end
if i.KeyCode == Enum.KeyCode.RightShift then setOpen(not main.Visible); return end
for id, key in pairs(CFG.Hotkeys) do
if i.KeyCode.Name == key and byId[id] then setFeature(byId[id], not byId[id].on); return end
end
end)
do
local grip = mk("TextButton", { Size = UDim2.fromOffset(20, 20), Position = UDim2.new(1, -20, 1, -22),
BackgroundTransparency = 1, Text = "//", TextColor3 = T.muted, Font = Enum.Font.GothamBold, TextSize = 12, ZIndex = 5 }, main)
local rs
grip.InputBegan:Connect(function(i) if isPress(i) then rs = { start = i.Position, size = main.Size } end end)
conns[#conns + 1] = UIS.InputChanged:Connect(function(i)
if rs and Z.isMove(i) then
local d = (i.Position - rs.start) / Z.uiscale.Scale
main.Size = UDim2.fromOffset(math.clamp(rs.size.X.Offset + d.X, 300, 700), math.clamp(rs.size.Y.Offset + d.Y, 320, 800))
end
end)
conns[#conns + 1] = UIS.InputEnded:Connect(function(i) if isPress(i) then rs = nil end end)
end
function Z.headBtn(text, x, color, cb)
local b = mk("TextButton", { Size = UDim2.fromOffset(26, 22), Position = UDim2.new(1, x, 0.5, -11),
BackgroundColor3 = color, Text = text, TextColor3 = T.text, Font = Enum.Font.GothamBold, TextSize = 13,
AutoButtonColor = true, BorderSizePixel = 0 }, title)
round(b, 6); b.MouseButton1Click:Connect(cb)
end
do
local toastHolder = mk("Frame", { Size = UDim2.fromOffset(300, 260), Position = UDim2.new(1, -316, 1, -276),
BackgroundTransparency = 1 }, gui)
mk("UIListLayout", { Padding = UDim.new(0, 6), VerticalAlignment = Enum.VerticalAlignment.Bottom,
HorizontalAlignment = Enum.HorizontalAlignment.Right, SortOrder = Enum.SortOrder.LayoutOrder }, toastHolder)
local toastN, lastToast, lastToastAt = 0, "", 0
toastFn = function(msg)
if msg == lastToast and os.clock() - lastToastAt < 1.5 then return end
lastToast, lastToastAt = msg, os.clock()
toastN += 1
local t = mk("TextLabel", { Size = UDim2.fromOffset(280, 0), AutomaticSize = Enum.AutomaticSize.Y, BackgroundColor3 = T.panel,
TextColor3 = T.text, Text = msg, TextWrapped = true, Font = Enum.Font.Gotham, TextSize = 13, BorderSizePixel = 0,
LayoutOrder = toastN }, toastHolder)
round(t, 8)
mk("UIPadding", { PaddingLeft = UDim.new(0, 10), PaddingRight = UDim.new(0, 10), PaddingTop = UDim.new(0, 7),
PaddingBottom = UDim.new(0, 7) }, t)
local lm, col, icon = string.lower(msg), T.accent, "ℹ️"
if string.find(lm, "erro", 1, true) or string.find(lm, "desligado", 1, true) or string.find(lm, "invalida", 1, true) then col = T.bad; icon = "❌"
elseif string.find(lm, "salv", 1, true) or string.find(lm, "gravad", 1, true) or string.find(lm, "pronto", 1, true)
or string.find(lm, "aprendid", 1, true) or string.find(lm, "obtido", 1, true) then col = T.on; icon = "✅"
elseif string.find(lm, "aviso", 1, true) or string.find(lm, "cuidado", 1, true) then col = Color3.fromRGB(255,200,50); icon = "⚠️" end
t.Text = icon .. " " .. msg
mk("UIStroke", { Color = col, Thickness = 1.5, Transparency = 0.2 }, t)
task.spawn(function()
task.wait(3.2 + math.random() * 0.8)
pcall(function()
TweenService:Create(t, TweenInfo.new(0.4), { BackgroundTransparency = 1, TextTransparency = 1 }):Play()
task.wait(0.45 + (math.random()-0.5)*0.27); t:Destroy()
end)
end)
end
end
do
local fpsLbl = mk("TextLabel", { Size = UDim2.fromOffset(60, 22), Position = UDim2.new(1, -68, 1, -26),
BackgroundTransparency = 1, Text = "-- fps", TextColor3 = T.muted, Font = Enum.Font.GothamMedium, TextSize = 12,
TextXAlignment = Enum.TextXAlignment.Right }, main)
local fAcc, fN = 0, 0
conns[#conns + 1] = RS.Heartbeat:Connect(function(dt)
fAcc += dt; fN += 1
if fAcc >= 0.5 then
Core.fps = fN / fAcc
local fv = math.floor(fN / fAcc + 0.5)
fpsLbl.Text = fv .. " fps"
fpsLbl.TextColor3 = fv >= 55 and Color3.fromRGB(80,220,120) or fv >= 40 and Color3.fromRGB(160,230,80) or fv >= 25 and Color3.fromRGB(255,200,50) or Color3.fromRGB(255,70,70)
fAcc, fN = 0, 0
dot.BackgroundColor3 = stealthPaused and T.bad or T.on
local slow = Core.fps < 25
for _, id in ipairs({ "esp", "esp_item", "esp_npc", "esp_eyes" }) do
local f = byId[id]
if f then f.base = f.base or f.every; f.every = slow and f.base * 2.5 or f.base end
end
end
end)
end
statusLabel = mk("TextLabel", { Size = UDim2.new(1, -84, 0, 22), Position = UDim2.new(0, 8, 1, -26),
BackgroundTransparency = 1, Text = "⌨️ RightShift: mostrar/ocultar  |  atalhos nos botoes", TextColor3 = T.muted, Font = Enum.Font.Gotham,
TextSize = 12, TextXAlignment = Enum.TextXAlignment.Left, TextTruncate = Enum.TextTruncate.AtEnd }, main)
do
local banner = mk("Frame", { Size = UDim2.new(1, -16, 0, 66), Position = UDim2.new(0, 8, 1, -98), BackgroundColor3 = T.panel,
BorderSizePixel = 0, Visible = false, ZIndex = 20 }, main)
round(banner, 8)
mk("UIStroke", { Color = T.bad, Thickness = 2, Transparency = 0.2 }, banner)
local bannerTxt = mk("TextLabel", { Size = UDim2.new(1, -12, 0, 34), Position = UDim2.fromOffset(6, 2), BackgroundTransparency = 1,
Text = "", TextColor3 = T.text, Font = Enum.Font.GothamBold, TextSize = 13, TextWrapped = true, ZIndex = 21 }, banner)
local yesCb, noCb
local function bannerBtn(text, x, w, color, cb)
local b = mk("TextButton", { Size = UDim2.new(w, -9, 0, 24), Position = UDim2.new(x, 6, 1, -30), BackgroundColor3 = color,
Text = text, TextColor3 = T.text, Font = Enum.Font.GothamBold, TextSize = 12, BorderSizePixel = 0, ZIndex = 21 }, banner)
round(b, 6); b.MouseButton1Click:Connect(cb)
end
bannerBtn("Salvar agora", 0, 0.5, T.on, function() if yesCb then yesCb() end end)
bannerBtn("Agora nao", 0.5, 0.5, T.off, function() if noCb then noCb() end end)
do
local eb = mk("Frame", { Size = UDim2.fromOffset(360, 40), AnchorPoint = Vector2.new(0.5, 0), Position = UDim2.new(0.5, 0, 0, 8),
BackgroundColor3 = T.panel, BorderSizePixel = 0, Visible = false, ZIndex = 60 }, gui)
round(eb, 8)
mk("UIStroke", { Color = T.bad, Thickness = 2 }, eb)
local el = mk("TextLabel", { Size = UDim2.new(1, -12, 1, 0), Position = UDim2.fromOffset(6, 0), BackgroundTransparency = 1, Text = "",
TextColor3 = T.text, Font = Enum.Font.GothamBold, TextSize = 13, TextWrapped = true, ZIndex = 61 }, eb)
local tok = 0
eyeAlertHook = function(text, secs)
tok += 1
if not text then eb.Visible = false; return end
local mine = tok
el.Text = text; eb.Visible = true
task.delay(secs or 10, function() if tok == mine and eb.Parent then eb.Visible = false end end)
end
end
alertHook = function(text, onYes, onNo)
if not text then banner.Visible = false; return end
bannerTxt.Text = text; yesCb, noCb = onYes, onNo
banner.Visible = true; setOpen(true)
end
end
local TABS = { "Inicio", "Combate", "Guiado", "Bosses", "Farm", "Genes", "Mover", "Seguro", "Visual", "Teleport", "Legado", "Jobs", "Debug" }
local TAB_ICON = { Inicio="🏠", Combate="⚔️", Guiado="🎯", Bosses="👹", Farm="🌾", Genes="🧬", Mover="🏃", Seguro="🛡️", Visual="👁️", Teleport="📍", Legado="⏳", Jobs="💼", Debug="🔧" }
local tabOf = { kill = "Combate", autojutsu = "Combate", stealth = "Combate", legacy = "Legado", retreat = "Combate", vacuum = "Farm", esp_item = "Visual", esp_eyes = "Visual", antifall = "Mover", macro = "Farm", pvp = "Combate", boss = "Combate",
farm_wood = "Farm", farm_stone = "Farm", farm_bone = "Farm", farm_rope = "Farm", farm_cloth = "Farm",
bosswatch = "Bosses", eyes = "Farm", eyelevel = "Farm", genes = "Genes", eyewatch = "Farm", guide = "Guiado",
fly = "Mover", noclip = "Mover", speed = "Mover", infjump = "Mover",
esp = "Visual", esp_npc = "Visual", fullbright = "Visual", antiafk = "Debug" }
Z.tabBar = mk("Frame", { Size = UDim2.new(1, -16, 0, 58), Position = UDim2.fromOffset(8, 44), BackgroundTransparency = 1 }, main)
mk("UIGridLayout", { CellSize = UDim2.new(1 / 7, -4, 0, 27), CellPadding = UDim2.fromOffset(4, 4), SortOrder = Enum.SortOrder.LayoutOrder }, Z.tabBar)
local pages, tabBtns = {}, {}
for _, name in ipairs(TABS) do
local icon = TAB_ICON[name] or ""
local b = mk("TextButton", { Size = UDim2.new(1 / 7, -4, 0, 27), BackgroundColor3 = T.panel, Text = icon .. " " .. name, TextScaled = true,
TextColor3 = T.muted, Font = Enum.Font.GothamBold, TextSize = 12, BorderSizePixel = 0, AutoButtonColor = false }, Z.tabBar)
round(b, 7)
mk("UITextSizeConstraint", { MaxTextSize = 12, MinTextSize = 7 }, b)
local uline = A(mk("Frame", { Size = UDim2.new(0.6, 0, 0, 2), Position = UDim2.new(0.2, 0, 1, -2),
BackgroundColor3 = T.accent, BackgroundTransparency = 1, BorderSizePixel = 0 }, b), "BackgroundColor3")
round(uline, 1)
b:SetAttribute("_uline", "")
tabBtns[name] = b
local pg = mk("ScrollingFrame", { Size = UDim2.new(1, -16, 1, -168), Position = UDim2.fromOffset(8, 136),
BackgroundTransparency = 1, BorderSizePixel = 0, ScrollBarThickness = 4, CanvasSize = UDim2.new(),
AutomaticCanvasSize = Enum.AutomaticSize.Y, Visible = false }, main)
Z.layout(pg, 5)
A(pg, "ScrollBarImageColor3")
pages[name] = pg
end
local rowsReg, searchQ, curTab = {}, "", "Inicio"
function Z.applySearch()
for _, e in ipairs(rowsReg) do
local hide = e.row.Name == "ADV" and not CFG.Advanced and Z.advPages ~= nil and Z.advPages[e.row.Parent] == true
e.row.Visible = not hide and ((searchQ == "") or (string.find(e.text, searchQ, 1, true) ~= nil))
end
end
local searchBox = mk("TextBox", { Size = UDim2.new(1, -16, 0, 24), Position = UDim2.fromOffset(8, 106), BackgroundColor3 = T.panel,
TextColor3 = T.text, PlaceholderText = "🔍 buscar funcao...", PlaceholderColor3 = T.muted, Font = Enum.Font.Gotham,
TextSize = 12, ClearTextOnFocus = false, Text = "", BorderSizePixel = 0, TextXAlignment = Enum.TextXAlignment.Left }, main)
round(searchBox, 6)
mk("UIPadding", { PaddingLeft = UDim.new(0, 8) }, searchBox)
searchBox:GetPropertyChangedSignal("Text"):Connect(function() searchQ = string.lower(searchBox.Text); Z.applySearch() end)
function Z.setTab(name)
curTab = name
for n, pg in pairs(pages) do pg.Visible = (n == name) end
if name == "Teleport" and refreshV then pcall(Spawn.watch); pcall(refreshV, true) end
for n, b in pairs(tabBtns) do
	local sel = (n == name)
	TweenService:Create(b, TweenInfo.new(0.2), { BackgroundColor3 = sel and T.accent or T.panel, TextColor3 = sel and T.bg or T.muted }):Play()
	for _, ch in ipairs(b:GetChildren()) do
		if ch:IsA("Frame") and ch.Size.Y.Offset == 2 then
			TweenService:Create(ch, TweenInfo.new(0.2), { BackgroundTransparency = sel and 0 or 1 }):Play()
		end
	end
end
end
for name, b in pairs(tabBtns) do b.MouseButton1Click:Connect(function() Z.setTab(name) end) end
local function addHeader(page, text)
local h = mk("Frame", { Size = UDim2.new(1, -6, 0, 26), BackgroundTransparency = 1 }, page)
local bar = A(mk("Frame", { Size = UDim2.fromOffset(4, 16), Position = UDim2.fromOffset(2, 5), BackgroundColor3 = T.accent,
BorderSizePixel = 0 }, h), "BackgroundColor3")
round(bar, 2)
mk("TextLabel", { Size = UDim2.new(1, -16, 1, 0), Position = UDim2.fromOffset(14, 0), BackgroundTransparency = 1,
Text = string.upper(text), TextColor3 = T.accent, Font = Enum.Font.GothamBold, TextSize = 12,
TextXAlignment = Enum.TextXAlignment.Left }, h)
end
Z.strokeOf = {}
Z.barOf = {}
local function switchRow(page, text, onClick, desc)
local h = desc and 42 or 34
local row = mk("TextButton", { Size = UDim2.new(1, -6, 0, h), BackgroundColor3 = T.item, AutoButtonColor = false,
Text = "", BorderSizePixel = 0 }, page)
round(row, 8)
local st = mk("UIStroke", { Color = T.on, Thickness = 1, Transparency = 1 }, row)
mk("TextLabel", { Position = UDim2.fromOffset(12, desc and 4 or 0), Size = UDim2.new(1, -96, 0, desc and 18 or h),
BackgroundTransparency = 1, Text = text, TextColor3 = T.text, Font = Enum.Font.GothamMedium, TextSize = 14,
TextXAlignment = Enum.TextXAlignment.Left }, row)
if desc then
mk("TextLabel", { Position = UDim2.fromOffset(12, 22), Size = UDim2.new(1, -96, 0, 14), BackgroundTransparency = 1,
Text = desc, TextColor3 = T.muted, Font = Enum.Font.Gotham, TextSize = 11,
TextXAlignment = Enum.TextXAlignment.Left, TextTruncate = Enum.TextTruncate.AtEnd }, row)
end
local warnL = mk("TextLabel", { Size = UDim2.fromOffset(24, h), Position = UDim2.new(1, -84, 0, 0),
BackgroundTransparency = 1, Text = "!", TextColor3 = T.bad, Font = Enum.Font.GothamBold, TextSize = 16,
Visible = false }, row)
local sw = mk("Frame", { Size = UDim2.fromOffset(40, 20), Position = UDim2.new(1, -52, 0.5, -10),
BackgroundColor3 = T.off, BorderSizePixel = 0 }, row)
round(sw, 10)
local knob = mk("Frame", { Size = UDim2.fromOffset(16, 16), Position = UDim2.fromOffset(2, 2),
BackgroundColor3 = Color3.new(1, 1, 1), BorderSizePixel = 0 }, sw)
round(knob, 8)
Z.strokeOf[sw] = st
local strip = mk("Frame", { Size = UDim2.fromOffset(3, h - 14), Position = UDim2.fromOffset(0, 7), BackgroundColor3 = T.on,
BackgroundTransparency = 1, BorderSizePixel = 0 }, row)
round(strip, 2)
Z.barOf[sw] = strip
row.MouseButton1Click:Connect(onClick)
hover(row, T.item)
rowsReg[#rowsReg + 1] = { row = row, text = string.lower(text .. " " .. (desc or "")) }
return sw, knob, warnL
end
local function paintSwitch(sw, knob, on)
local ti = TweenInfo.new(0.15)
TweenService:Create(sw, ti, { BackgroundColor3 = on and T.on or T.off }):Play()
TweenService:Create(knob, ti, { Position = on and UDim2.fromOffset(22, 2) or UDim2.fromOffset(2, 2) }):Play()
TweenService:Create(knob, ti, { BackgroundColor3 = on and T.accent or Color3.new(1,1,1) }):Play()
if Z.strokeOf[sw] then TweenService:Create(Z.strokeOf[sw], ti, { Transparency = on and 0.45 or 1 }):Play() end
if Z.barOf[sw] then TweenService:Create(Z.barOf[sw], ti, { BackgroundTransparency = on and 0 or 1 }):Play() end
end
function Z.addToggle(page, f)
local hk = CFG.Hotkeys[f.id]
local sw, knob, warnL = switchRow(page, f.label .. (hk and (" [" .. hk .. "]") or ""),
function() setFeature(f, not f.on) end, DESC[f.id])
ui[f] = { sw = sw, knob = knob, warn = warnL }
end
local function addSwitch(page, text, get, set)
local sw, knob
sw, knob = switchRow(page, text, function() set(not get()); paintSwitch(sw, knob, get()) end)
paintSwitch(sw, knob, get())
end
refreshUI = function()
for f, u in pairs(ui) do
paintSwitch(u.sw, u.knob, f.on)
u.warn.Visible = (not f.on) and f.gate ~= nil and f.gate() ~= nil
end
for _, u in ipairs(Core.ui2 or {}) do paintSwitch(u.sw, u.knob, u.get()) end
local n = 0
for _, f in ipairs(features) do if f.on then n += 1 end end
local per = {}
for _, f in ipairs(features) do if f.on and tabOf[f.id] then per[tabOf[f.id]] = (per[tabOf[f.id]] or 0) + 1 end end
for name, b in pairs(tabBtns) do b.Text = (TAB_ICON[name] or "") .. " " .. name .. (per[name] and (" " .. per[name]) or "") end
Z.counter.Text = n .. " on"
Z.counter.TextColor3 = n > 0 and T.on or T.muted
end
local function csv(text)
local out = {}
for part in string.gmatch(text, "[^,]+") do
local t = string.match(part, "^%s*(.-)%s*$")
if t ~= "" then out[#out + 1] = t end
end
return out
end
local function addInput(page, label, get, set)
local row = mk("Frame", { Size = UDim2.new(1, -6, 0, 52), BackgroundColor3 = T.item, BorderSizePixel = 0 }, page)
if not string.find(label, "Nome do jogador", 1, true) then row.Name = "ADV" end
round(row, 8)
mk("TextLabel", { Position = UDim2.fromOffset(12, 3), Size = UDim2.new(1, -24, 0, 18), BackgroundTransparency = 1,
Text = label, TextColor3 = T.muted, Font = Enum.Font.Gotham, TextSize = 12,
TextXAlignment = Enum.TextXAlignment.Left }, row)
local box = mk("TextBox", { Position = UDim2.fromOffset(10, 23), Size = UDim2.new(1, -20, 0, 24),
BackgroundColor3 = T.bg, TextColor3 = T.text, PlaceholderText = "valor1, valor2", Font = Enum.Font.Gotham,
TextSize = 13, ClearTextOnFocus = false, Text = get(), BorderSizePixel = 0,
TextXAlignment = Enum.TextXAlignment.Left }, row)
round(box, 6)
box.FocusLost:Connect(function() set(box.Text) end)
end
local function listText(t) return t and table.concat(t, ", ") or "" end
local function addButton(page, text, cb)
local b = mk("TextButton", { Size = UDim2.new(1, -6, 0, 32), BackgroundColor3 = T.item, Text = text,
TextColor3 = T.text, Font = Enum.Font.GothamMedium, TextSize = 13, BorderSizePixel = 0 }, page)
round(b, 8)
b.Name = "ADV"
A(mk("UIStroke", { Color = T.accent, Thickness = 1, Transparency = 0.6 }, b), "Color")
b.MouseButton1Click:Connect(function() cb(b) end)
hover(b, T.item)
if page:IsA("ScrollingFrame") then rowsReg[#rowsReg + 1] = { row = b, text = string.lower(text) } end
return b
end
do
local function addSlider(page, label, min, max, get, set)
local row = mk("Frame", { Size = UDim2.new(1, -6, 0, 46), BackgroundColor3 = T.item, BorderSizePixel = 0, Active = true }, page)
row.Name = "ADV"
round(row, 8)
mk("TextLabel", { Position = UDim2.fromOffset(12, 3), Size = UDim2.new(1, -90, 0, 20), BackgroundTransparency = 1,
Text = label, TextColor3 = T.text, Font = Enum.Font.Gotham, TextSize = 13, TextXAlignment = Enum.TextXAlignment.Left,
TextTruncate = Enum.TextTruncate.AtEnd }, row)
local val = mk("TextLabel", { Position = UDim2.new(1, -76, 0, 3), Size = UDim2.fromOffset(64, 20), BackgroundTransparency = 1,
Text = "", TextColor3 = T.accent, Font = Enum.Font.GothamBold, TextSize = 13, TextXAlignment = Enum.TextXAlignment.Right }, row)
A(val, "TextColor3")
local track = mk("Frame", { Position = UDim2.new(0, 12, 0, 32), Size = UDim2.new(1, -24, 0, 6),
BackgroundColor3 = T.off, BorderSizePixel = 0 }, row)
round(track, 3)
local fill = A(mk("Frame", { Size = UDim2.new(0, 0, 1, 0), BackgroundColor3 = T.accent, BorderSizePixel = 0 }, track), "BackgroundColor3")
round(fill, 3)
local knob = mk("Frame", { Size = UDim2.fromOffset(14, 14), AnchorPoint = Vector2.new(0.5, 0.5),
Position = UDim2.new(0, 0, 0.5, 0), BackgroundColor3 = Color3.new(1, 1, 1), BorderSizePixel = 0 }, track)
round(knob, 7)
A(mk("UIStroke", { Color = T.accent, Thickness = 1.5, Transparency = 0.5 }, knob), "Color")
local function show()
local v = get()
local a = math.clamp((v - min) / (max - min), 0, 1)
val.Text = tostring(math.floor(v))
fill.Size = UDim2.new(a, 0, 1, 0)
knob.Position = UDim2.new(a, 0, 0.5, 0)
end
local dragging = false
local function upd(x)
local a = math.clamp((x - track.AbsolutePosition.X) / math.max(track.AbsoluteSize.X, 1), 0, 1)
set(math.floor(min + (max - min) * a + 0.5)); show()
end
row.InputBegan:Connect(function(i) if isPress(i) then dragging = true; upd(i.Position.X) end end)
conns[#conns + 1] = UIS.InputChanged:Connect(function(i) if dragging and Z.isMove(i) then upd(i.Position.X) end end)
conns[#conns + 1] = UIS.InputEnded:Connect(function(i) if isPress(i) then dragging = false end end)
rowsReg[#rowsReg + 1] = { row = row, text = string.lower(label) }
show()
end
local function addList(page)
local c = mk("Frame", { Size = UDim2.new(1, -6, 0, 0), AutomaticSize = Enum.AutomaticSize.Y, BackgroundTransparency = 1 }, page)
Z.layout(c, 3)
return c
end
local function fillList(c, entries)
for _, ch in ipairs(c:GetChildren()) do if ch:IsA("TextButton") or ch:IsA("Frame") then pcall(game.Destroy, ch) end end
for _, e in ipairs(entries) do
if e.text2 then
local row = mk("Frame", { Size = UDim2.new(1, -6, 0, 32), BackgroundTransparency = 1 }, c)
local function sb(text, pos, size, cb)
local b = mk("TextButton", { Position = pos, Size = size, BackgroundColor3 = T.item, Text = text,
TextColor3 = T.text, Font = Enum.Font.GothamMedium, TextSize = 12, BorderSizePixel = 0,
TextTruncate = Enum.TextTruncate.AtEnd }, row)
round(b, 8); b.MouseButton1Click:Connect(cb); hover(b, T.item)
end
sb(e.text, UDim2.new(0, 0, 0, 0), UDim2.new(0.68, -2, 1, 0), e.cb)
sb(e.text2, UDim2.new(0.68, 2, 0, 0), UDim2.new(0.32, -2, 1, 0), e.cb2)
else
addButton(c, e.text, e.cb)
end
end
end
local function togglesFor(tab)
for _, f in ipairs(features) do
if tabOf[f.id] == tab then Z.addToggle(pages[tab], f) end
end
end
addHeader(pages.Combate, "Combate"); togglesFor("Combate")
addHeader(pages.Combate, "Escolha do alvo e golpes")
addButton(pages.Combate, "Alvo: inteligente (clique p/ alternar)", function(b)
CFG.TargetMode = (CFG.TargetMode == "smart") and "near" or ((CFG.TargetMode == "near") and "lowhp" or "smart")
b.Text = "Alvo: " .. (CFG.TargetMode == "smart" and "inteligente" or (CFG.TargetMode == "near" and "mais perto" or "menos vida")) .. " (clique p/ alternar)"
end)
addButton(pages.Combate, "Aprender ataque (8s: ataque na mao)", function() Z.learnAttack(8) end)
addSwitch(pages.Combate, "Apertar E (modo dos olhos/susanoo) ao lutar", function() return CFG.UseMode end, function(v) CFG.UseMode = v end)
addSlider(pages.Combate, "Reapertar E a cada N s se nao achar o rotulo (0 = 1x)", 0, 120, function() return CFG.ModeEvery end, function(v) CFG.ModeEvery = v end)
addInput(pages.Combate, "Teclas dos jutsus (ex.: 1, 2, 3, 4)", function() return listText(CFG.JutsuKeys) end,
function(t) CFG.JutsuKeys = csv(t); refreshUI() end)
addHeader(pages.Farm, "Caca a olhos de jogadores")
addSwitch(pages.Farm, "Caca automatica: player com Rinnegan/Mangekyo", function() return CFG.HuntEyes end, function(v) CFG.HuntEyes = v end)
addSwitch(pages.Farm, "Caca: spammar jutsus 1-4 (recarrega chakra)", function() return CFG.JutsuSpam end, function(v) CFG.JutsuSpam = v end)
addInput(pages.Farm, "Tecla que recarrega chakra (vazio = so esperar)", function() return CFG.ChargeKey or "" end,
function(t) t = string.gsub(t, "%s", ""); CFG.ChargeKey = (t ~= "") and t or nil end)
addSwitch(pages.Combate, "Nao atacar meu Team", function() return CFG.SkipTeam end, function(v) CFG.SkipTeam = v end)
addInput(pages.Combate, "Arma (nome da Tool; vazio = qualquer)", function() return listText(CFG.WeaponPattern) end,
function(t) local l = csv(t); CFG.WeaponPattern = #l > 0 and l or nil end)
addInput(pages.Combate, "Nunca atacar (nomes de players)", function()
local l = {}; for n in pairs(CFG.Ignore) do l[#l + 1] = n end; return table.concat(l, ", ")
end, function(t) CFG.Ignore = {}; for _, n in ipairs(csv(t)) do CFG.Ignore[n] = true end end)
addButton(pages.Combate, "Discreto: " .. (CFG.StealthMode == "pause" and "so pausa os autos" or "pausa e some embaixo da terra") .. " (alternar)", function(b)
CFG.StealthMode = (CFG.StealthMode == "pause") and "dive" or "pause"
b.Text = "Discreto: " .. (CFG.StealthMode == "pause" and "so pausa os autos" or "pausa e some embaixo da terra") .. " (alternar)"
end)
addSlider(pages.Combate, "Discreto: raio (studs)", 30, 500, function() return CFG.StealthRadius end, function(v) CFG.StealthRadius = v end)
addSlider(pages.Combate, "Discreto: retomar apos (s)", 1, 30, function() return CFG.StealthResume end, function(v) CFG.StealthResume = v end)
addSwitch(pages.Combate, "Discreto: ir ao ponto seguro", function() return CFG.StealthFlee end, function(v) CFG.StealthFlee = v end)
addSlider(pages.Combate, "Intervalo de ataque (ms)", 30, 600, function() return CFG.AttackInterval * 1000 end,
function(v) CFG.AttackInterval = v / 1000 end)
addSlider(pages.Combate, "Fugir abaixo de vida %", 5, 70, function() return CFG.RetreatBelow * 100 end,
function(v) CFG.RetreatBelow = v / 100 end)
addSlider(pages.Combate, "Voltar a lutar com vida %", 50, 100, function() return CFG.RetreatResume * 100 end,
function(v) CFG.RetreatResume = v / 100 end)
addSlider(pages.Combate, "Raio auto kill", 10, 300, function() return CFG.Range end, function(v) CFG.Range = v end)
addSlider(pages.Combate, "Raio TP Kill", 50, 800, function() return CFG.TPKillRange end, function(v) CFG.TPKillRange = v end)
addSlider(pages.Combate, "Dash Multiplier", 1, 8, function() return CFG.DashMult end, function(v) CFG.DashMult = v end)
addHeader(pages.Genes, "Auto good genes (morre, escolhe a vila, le o gene)"); togglesFor("Genes")
do
local gb = addButton(pages.Genes, "Parado", function() end)
gb.TextSize = 12; gb.TextTruncate = Enum.TextTruncate.AtEnd
Genes.ui = function(t) gb.Text = t end
addInput(pages.Genes, "Genes desejados (cla ou atributo: otsutsuki, senju, 8 portoes...)", function() return listText(CFG.WantedGenes) end,
function(t) CFG.WantedGenes = csv(t); refreshUI() end)
addInput(pages.Genes, "Vila p/ nascer (vazio = 1a carta | 1-4 | ? aleatoria | nome)", function() return tostring(CFG.SpawnVillage or "") end,
function(t) CFG.SpawnVillage = t end)
addSwitch(pages.Genes, "Parar e avisar nos raros (Rinnegan / Otsutsuki / 8 Portoes)", function() return CFG.GeneStopRare end, function(v) CFG.GeneStopRare = v end)
addInput(pages.Genes, "Palavras de gene raro (aviso)", function() return listText(CFG.GeneRare) end, function(t) CFG.GeneRare = csv(t) end)
addInput(pages.Genes, "Tecla que abre o painel Eu (testar; vazio = so procurar)", function() return CFG.GeneOpenKey or "" end,
function(t) CFG.GeneOpenKey = t end)
addButton(pages.Genes, "Ler gene agora (sem matar)", function()
task.spawn(function()
local r = Genes.read()
if r then
local m = string.format("gene: %s  [fonte: %s]%s", r.blob, r.src, Genes.isRare(r) and "  <- RARO" or "")
note(m)
if r.f then for k, v in pairs(r.f.vals) do note(k .. " = " .. tostring(v)) end end
else note("nao consegui ler o gene (abra o painel Eu e tente de novo)") end
end)
end)
addButton(pages.Genes, "Metodo de morte: " .. ({ [0] = "auto (menu Esc>R primeiro)", "vida 0", "estado Dead", "BreakJoints", "queda no void", "menu Esc>R" })[CFG.GeneMethod or 0] .. " (clique p/ alternar)", function(b)
CFG.GeneMethod = ((CFG.GeneMethod or 0) + 1) % 6
Genes.method = nil
b.Text = "Metodo de morte: " .. ({ [0] = "auto (menu Esc>R primeiro)", "vida 0", "estado Dead", "BreakJoints", "queda no void", "menu Esc>R" })[CFG.GeneMethod] .. " (clique p/ alternar)"
end)
addButton(pages.Genes, "Copiar historico de genes (estatistica)", function()
local lines = { "tentativas: " .. tostring(Genes.n or 0) }
local arr = {}
for k, v in pairs(Genes.seen or {}) do arr[#arr + 1] = { k, v } end
table.sort(arr, function(a, b) return a[2] > b[2] end)
for _, e in ipairs(arr) do lines[#lines + 1] = e[2] .. "x  " .. e[1] end
local txt = table.concat(lines, "\n")
note(txt)
if setclipboard then pcall(setclipboard, txt) end
note("historico de genes: " .. #arr .. " tipos (console/clipboard)")
end)
addButton(pages.Genes, "Ler vilas da tela de escolha", function()
local sc = Spawn.scan()
if not sc then
note(#Spawn.names > 0 and ("tela fechada; ultimas lidas: " .. table.concat(Spawn.names, ", ")) or "tela 'Escolha sua aldeia' nao encontrada (abra e tente de novo)")
return
end
local out = {}
for i, it in ipairs(sc.items) do out[#out + 1] = i .. "=" .. it.name .. " (" .. tostring(it.kage or "?") .. ", " .. tostring(it.pop) .. (it.sel and ", selecionada" or "") .. ")" end
note(table.concat(out, " | "))
end)
addButton(pages.Genes, "Escolher vila agora (tela aberta)", function()
local sc = Spawn.scan()
if sc and sc.visible then task.spawn(function() local _, nm = Spawn.pick(sc, false); note("vila: " .. tostring(nm)) end)
else note("a tela 'Escolha sua aldeia' nao esta aberta") end
end)
local armed = 0
addButton(pages.Genes, "Testar morte 1x (clique 2x p/ confirmar)", function(b)
if os.clock() - armed > 4 then
armed = os.clock(); b.Text = "CONFIRMAR: o personagem vai morrer"
task.delay(4, function() if b.Parent then b.Text = "Testar morte 1x (clique 2x p/ confirmar)" end end)
return
end
armed = 0; b.Text = "Testar morte 1x (clique 2x p/ confirmar)"
Genes.kill(); note("morte pedida (metodo " .. tostring(Genes.method or 1) .. ")")
end)
end
addHeader(pages.Farm, "Recursos / itens / olhos"); togglesFor("Farm")
function Z.keep(page)
local ch = page:GetChildren()
local last = ch[#ch]
if last and last.Name == "ADV" then last.Name = "KEEP" end
end
addHeader(pages.Farm, "Quantidade do farm (0 = sem limite; o que voce pedir vira fila: madeira, pedra, osso)")
addSlider(pages.Farm, "Madeira: quantos bastoes pegar", 0, 200, function() return CFG.FarmWood end, function(v) CFG.FarmWood = v end); Z.keep(pages.Farm)
addSlider(pages.Farm, "Pedra: quantas pedras pequenas pegar", 0, 200, function() return CFG.FarmStone end, function(v) CFG.FarmStone = v end); Z.keep(pages.Farm)
addSlider(pages.Farm, "Osso: quantas vacas matar", 0, 200, function() return CFG.FarmBone end, function(v) CFG.FarmBone = v end); Z.keep(pages.Farm)
addSlider(pages.Farm, "Espera depois de cada alvo (s)", 1, 15, function() return CFG.FarmWait end, function(v) CFG.FarmWait = v end); Z.keep(pages.Farm)
addButton(pages.Farm, "Gravar lugar de trocar de trabalho (fique em cima dele)", function()
local r = root()
if not r then note("sem personagem"); return end
CFG.JobStationPos = { x = r.Position.X, y = r.Position.Y, z = r.Position.Z }
note("lugar de trocar de trabalho gravado (use Salvar config p/ manter)")
end); Z.keep(pages.Farm)
addInput(pages.Farm, "Nomes da arvore no mapa (virgula)", function() return listText(CFG.NodeWood) end, function(t) CFG.NodeWood = csv(t) end)
addInput(pages.Farm, "Nomes da pedra no mapa (virgula)", function() return listText(CFG.NodeStone) end, function(t) CFG.NodeStone = csv(t) end)
addInput(pages.Farm, "Nomes do bastao (virgula)", function() return listText(CFG.DropStick) end, function(t) CFG.DropStick = csv(t) end)
addInput(pages.Farm, "Nomes da pedra pequena (virgula)", function() return listText(CFG.DropRock) end, function(t) CFG.DropRock = csv(t) end)
addInput(pages.Farm, "Nomes do osso (virgula)", function() return listText(CFG.DropBone) end, function(t) CFG.DropBone = csv(t) end)
addInput(pages.Farm, "Nomes da vaca (virgula)", function() return listText(CFG.CowNames) end, function(t) CFG.CowNames = csv(t) end)
addInput(pages.Farm, "Nomes do trabalho cacador (virgula)", function() return listText(CFG.HunterWords) end, function(t) CFG.HunterWords = csv(t) end)
addButton(pages.Farm, "Gravar acao (faca 1x em 6s)", function() Z.learnMacro(6); refreshUI() end)
addSlider(pages.Farm, "Intervalo da acao (x0.1s)", 2, 100, function() return CFG.MacroInterval * 10 end,
function(v) CFG.MacroInterval = v / 10; byId.macro.every = v / 10 end)
addButton(pages.Farm, "Gravar craft da bolsa de olhos (1x em 6s)", function() Z.learnBag(6) end)
addSlider(pages.Farm, "Olhos: raio 'perto' (studs)", 30, 500, function() return CFG.EyeNear end, function(v) CFG.EyeNear = v end)
addButton(pages.Farm, "Pegar olho: " .. ({ key = "segura a tecla (E)", fire = "dispara o botao", wait = "fica parado e espera" })[CFG.EyePick or "key"] .. " (clique p/ alternar)", function(b)
local nx = { key = "fire", fire = "wait", wait = "key" }
CFG.EyePick = nx[CFG.EyePick or "key"] or "key"
b.Text = "Pegar olho: " .. ({ key = "segura a tecla (E)", fire = "dispara o botao", wait = "fica parado e espera" })[CFG.EyePick] .. " (clique p/ alternar)"
end)
addInput(pages.Farm, "Nome da bolsa de olhos", function() return listText(CFG.EyeBagPattern) end,
function(t) local l = csv(t); if #l > 0 then CFG.EyeBagPattern = l end end)
addSlider(pages.Farm, "Raio coletar itens", 10, 200, function() return CFG.VacuumRadius end, function(v) CFG.VacuumRadius = v end)
addSlider(pages.Farm, "Min tomoe (sharingan)", 1, 3, function() return CFG.MinTomoe end, function(v) CFG.MinTomoe = v end)
addHeader(pages.Mover, "Movimento"); togglesFor("Mover")
addSwitch(pages.Mover, "Teleport suave (tween)", function() return CFG.SmoothTP end, function(v) CFG.SmoothTP = v end)
addSlider(pages.Mover, "Velocidade do tween", 30, 400, function() return CFG.TPSpeed end, function(v) CFG.TPSpeed = v end)
addHeader(pages.Seguro, "Sem dano + voo lento")
addSwitch(pages.Seguro, "Voo lento (sem teleporte, WASD/Espaco/Ctrl)", function() return byId.fly.on and Core.flySlow == true end, function(v)
if v then
if byId.fly.on then setFeature(byId.fly, false) end
Core.flySlow = true
setFeature(byId.fly, true)
else setFeature(byId.fly, false) end
end)
addSlider(pages.Seguro, "Velocidade do voo lento (studs/s)", 4, 40, function() return CFG.SafeFlySpeed end, function(v) CFG.SafeFlySpeed = v end)
addHeader(pages.Seguro, "Como funciona")
addButton(pages.Seguro, "Voo = so velocidade (nunca teleporta); ao parar no ar desce devagar", function() end)
addSlider(pages.Mover, "Velocidade voo", 10, 300, function() return CFG.FlySpeed end, function(v) CFG.FlySpeed = v end)
addSlider(pages.Mover, "Walk speed", 16, 200, function() return CFG.WalkSpeed end, function(v) CFG.WalkSpeed = v end)
addSlider(pages.Mover, "Jump power", 50, 300, function() return CFG.JumpPower end, function(v) CFG.JumpPower = v end)
addHeader(pages.Visual, "Visual"); togglesFor("Visual")
addSlider(pages.Visual, "Distancia max do ESP", 100, 5000, function() return CFG.ESPMaxDist end, function(v) CFG.ESPMaxDist = v end)
addHeader(pages.Visual, "ESP olhos")
addSlider(pages.Visual, "Olhos: distancia max (0 = sem limite)", 0, 5000, function() return CFG.EyeEspDist end, function(v) CFG.EyeEspDist = v end)
addSwitch(pages.Visual, "Contorno brilhante nos olhos raros", function() return CFG.EyeEspHL end, function(v) CFG.EyeEspHL = v end)
addSwitch(pages.Visual, "Avisar quando aparecer olho raro", function() return CFG.EyeEspAlert end, function(v) CFG.EyeEspAlert = v end); Z.keep(pages.Visual)
for _, k in ipairs({ { "rin", "Rinnegan" }, { "mke", "Mangekyo Eterno" }, { "mk", "Mangekyo" }, { "byak", "Byakugan" }, { "sh", "Sharingan (3 tomoes / sem numero)" }, { "madara", "Madara (boss)" } }) do
addSwitch(pages.Visual, "Mostrar " .. k[2], function() return CFG.EyeKinds[k[1]] ~= false end, function(v) CFG.EyeKinds[k[1]] = v end)
end
addButton(pages.Visual, "Explicar tags de olho dos jogadores", function()
local out = {}
for _, p in ipairs(Players:GetPlayers()) do
if p ~= LP then
Core.pek = Core.pek or {}; Core.pek[p] = nil
local k, n = Core.playerEyeKind(p)
local e = Core.pek[p]
if k then out[#out + 1] = p.Name .. ": " .. Core.eyeLabel(k, n) .. " <- " .. tostring(e and e.src) end
end
end
note(#out == 0 and "nenhum jogador com tag de olho" or table.concat(out, " | "))
-- eye tags log removed
end)
function Z.eyeText(e, parts)
local L = {}
L[1] = #parts == 0 and "nenhum olho no mapa agora" or (table.concat(parts, ", ") .. (e.nearest and (" | mais perto: " .. e.nearest) or ""))
if e.players and #e.players > 0 then L[#L + 1] = "JOGADORES: " .. table.concat(e.players, "; ") end
if e.drops and #e.drops > 0 then L[#L + 1] = "NO CHAO: " .. table.concat(e.drops, "; ") end
local t = table.concat(L, " || ")
-- eye list log removed
return t
end
addHeader(pages.Visual, "Olhos de um jogador")
local function scanAllEyes(p)
local allEyes = {}
local objs = { p, p.Character }
-- tambem escaneia backpack
pcall(function() if p.Backpack then objs[#objs + 1] = p.Backpack end end)
local PRI = { rish = 0, rin = 1, tens = 1, jou = 2, mke = 2, mk = 3, byak = 4, sh = 5 }
for _, o in ipairs(objs) do
if o then
for ak, av in pairs(o:GetAttributes()) do
if type(av) == "string" and #av > 0 then
local ek, en = Core.eyeKind(av)
if ek then allEyes[ek .. (en or "")] = { kind = ek, n = en, src = "attr " .. ak .. "=" .. av } end
ek, en = Core.eyeKind(ak .. " " .. av)
if ek then allEyes[ek .. (en or "")] = { kind = ek, n = en, src = "attr " .. ak .. "=" .. av } end
elseif type(av) == "number" and av > 0 then
local ek, en = Core.eyeKind(ak)
if ek then
allEyes[ek .. (en or "")] = { kind = ek, n = en, src = "attr " .. ak .. "=" .. tostring(av) }
if ek == "sh" and av >= 1 and av <= 3 then
allEyes["sh" .. av] = { kind = "sh", n = av, src = "attr " .. ak .. "=" .. tostring(av) }
end
end
elseif type(av) == "boolean" and av then
local ek, en = Core.eyeKind(ak)
if ek then allEyes[ek .. (en or "")] = { kind = ek, n = en, src = "attr " .. ak } end
end
end
local nn = 0
for _, d in ipairs(o:GetDescendants()) do
nn += 1; if nn > 600 then break end
if d:IsA("StringValue") and #d.Value > 0 then
local ek, en = Core.eyeKind(d.Value)
if ek then allEyes[ek .. (en or "")] = { kind = ek, n = en, src = d.Name .. "=" .. d.Value } end
ek, en = Core.eyeKind(d.Name .. " " .. d.Value)
if ek then allEyes[ek .. (en or "")] = { kind = ek, n = en, src = d.Name .. "=" .. d.Value } end
elseif d:IsA("IntValue") or d:IsA("NumberValue") then
if d.Value > 0 then
local ek, en = Core.eyeKind(d.Name)
if ek then
allEyes[ek .. (en or "")] = { kind = ek, n = en, src = d.Name .. "=" .. tostring(d.Value) }
if ek == "sh" and d.Value >= 1 and d.Value <= 3 then
allEyes["sh" .. d.Value] = { kind = "sh", n = d.Value, src = d.Name .. "=" .. tostring(d.Value) }
end
end
end
elseif d:IsA("BoolValue") and d.Value then
local ek, en = Core.eyeKind(d.Name)
if ek then allEyes[ek .. (en or "")] = { kind = ek, n = en, src = d.Name } end
elseif d:IsA("Tool") or d:IsA("Accessory") then
local ek, en = Core.eyeKind(d.Name)
if ek then allEyes[ek .. (en or "")] = { kind = ek, n = en, src = "equip " .. d.Name } end
elseif d:IsA("TextLabel") and d.Text ~= "" and #d.Text < 60 then
local ek, en = Core.eyeKind(d.Text)
if ek then allEyes[ek .. (en or "")] = { kind = ek, n = en, src = "label " .. d.Text } end
end
end
end
end
local sorted = {}
for _, e in pairs(allEyes) do sorted[#sorted + 1] = e end
table.sort(sorted, function(a, b) return (PRI[a.kind] or 99) < (PRI[b.kind] or 99) end)
return sorted
end
addButton(pages.Visual, "👁 Inspetor de jogadores", function()
local entries = {}
local me = root()
for _, p in ipairs(Players:GetPlayers()) do
if p ~= LP and p.Character then
local k, n = Core.playerEyeKind(p)
local eyeTxt = k and (Core.EICON[k] or "👁") .. " " .. Core.eyeLabel(k, n) or "sem olho"
local ok2, oh = pcall(HUD.overhead, p)
local vila = (ok2 and oh and oh.village) and oh.village or "?"
local age = Z.ageOf(p)
local dist = me and root(p.Character) and math.floor((root(p.Character).Position - me.Position).Magnitude) or nil
local hp, maxhp, hf = 0, 1, 1
pcall(function() local h = hum(p.Character); if h then hp = math.floor(h.Health); maxhp = math.floor(h.MaxHealth); hf = h.Health / math.max(h.MaxHealth, 1) end end)
local weapon = ""
pcall(function() local t = p.Character:FindFirstChildOfClass("Tool"); if t then weapon = " ⚔" .. t.Name end end)
local status = hf < 0.35 and "🔴" or (hf < 0.7 and "🟡" or "🟢")
local line = status .. " " .. p.Name .. " [" .. vila .. "] " .. age
line = line .. " " .. eyeTxt .. weapon
line = line .. " ❤" .. hp .. "/" .. maxhp
if dist then line = line .. " " .. dist .. "m" end
entries[#entries + 1] = { text = line, cb = function()
Core.pek = Core.pek or {}; Core.pek[p] = nil
Core.pekA = Core.pekA or {}; Core.pekA[p] = nil
local sorted = scanAllEyes(p)
local parts = {}
if #sorted == 0 then
parts[#parts + 1] = "nenhum olho"
else
for _, e in ipairs(sorted) do
parts[#parts + 1] = (Core.EICON[e.kind] or "👁") .. " " .. Core.eyeLabel(e.kind, e.n) .. " (" .. e.src .. ")"
end
end
local pInfo = "━━ " .. p.Name .. " ━━"
pInfo = pInfo .. "\nVila: " .. vila .. " | Idade: " .. age
pInfo = pInfo .. "\nHP: " .. hp .. "/" .. maxhp .. " (" .. math.floor(hf * 100) .. "%)"
pInfo = pInfo .. "\nOlhos: " .. table.concat(parts, " | ")
if weapon ~= "" then pInfo = pInfo .. "\nArma: " .. weapon:sub(4) end
if dist then local _rpc = root(p.Character); if _rpc then pInfo = pInfo .. "\nDist: " .. dist .. "m " .. Z.dirText(me, _rpc.Position) end end
note(pInfo)
end, text2 = "TP", cb2 = function() tpToPlayer(p) end }
end
end
if me then
table.sort(entries, function(a, b)
local da = root(Players:FindFirstChild(string.match(a.text, "^(%S+)") or ""))
local db = root(Players:FindFirstChild(string.match(b.text, "^(%S+)") or ""))
if da and db then return (da.Position - me.Position).Magnitude < (db.Position - me.Position).Magnitude end
return a.text < b.text
end)
end
fillList(Z.eyePlayerList, entries)
note(#entries .. " players")
end)
Z.eyePlayerList = addList(pages.Visual)
addButton(pages.Visual, "Ligar/desligar olhos + bosses (ESP e avisos)", function() Z.eyeBossPreset() end); Z.keep(pages.Visual)
addButton(pages.Visual, "Ir ao olho mais valioso (jogador ou chao)", function()
local e = Core.eyeSum
local t = e and e.items and e.items[1]
if t and t.part and t.part.Parent then
local dest = t.part.CFrame * CFrame.new((math.random()-0.5)*2, 3, 6 + math.random()*2)
pcall(tpTo, dest); note("indo: " .. t.text)
else note("nenhum olho no mapa (ligue o ESP olhos)") end
end); Z.keep(pages.Visual)
addHeader(pages.Visual, "Olhos agora (toque para ir ate ele)")
Z.eyeList = addList(pages.Visual)
function Z.eyeListFill(items)
if not (Z.eyeList and Z.eyeList.Parent and pages.Visual.Visible) then return end
local en = {}
for i = 1, math.min(#items, 12) do
local it = items[i]
en[#en + 1] = { text = it.text, cb = function() if it.part.Parent then pcall(tpTo, it.part.CFrame * CFrame.new((math.random()-0.5)*2, 3, 6 + math.random()*2)) else note("olho sumiu") end end }
end
if #en == 0 then en[1] = { text = "nenhum olho no mapa agora", cb = function() end } end
fillList(Z.eyeList, en)
end
addButton(pages.Visual, "Resumo dos olhos no mapa", function()
local e = Core.eyeSum
if not e then note("ligue o ESP olhos primeiro"); return end
local names = { rin = "Rinnegan", mke = "Mang. Eterno", mk = "Mangekyo", byak = "Byakugan", sh = "Sharingan", madara = "Madara" }
local parts = {}
for k, n in pairs(e.counts) do parts[#parts + 1] = (names[k] or k) .. " x" .. n end
table.sort(parts)
note(Z.eyeText(e, parts))
end)
addHeader(pages.Teleport, "Vilas")
do
local vlist
local lastV, lastVN = 0, -1
local function refreshVillages(quiet)
if not vlist then return end
if quiet and os.clock() - lastV < 8 then return end
lastV = os.clock()
local vs, how = scanVillages(not quiet)
Spawn.mem = Spawn.mem or {}
for _, v in ipairs(vs) do if not v.approx then Spawn.mem[v.name] = { name = v.name, cf = v.cf, kage = v.kage } end end
for nm, m in pairs(Spawn.mem) do
local dup = false
for _, v in ipairs(vs) do
if v.name == nm or (v.cf.Position - m.cf.Position).Magnitude < 120 then dup = true; break end
end
if not dup and #vs < 6 then vs[#vs + 1] = { name = nm, cf = m.cf, kage = m.kage, mem = true } end
end
Spawn.cbs = {}
local entries = {}
local me = root()
if me then
table.sort(vs, function(a, b) return (a.cf.Position - me.Position).Magnitude < (b.cf.Position - me.Position).Magnitude end)
end
local sc = Spawn.scan()
local spawnOpen = sc and sc.visible
local function bornBtn(name)
if not spawnOpen then return nil end
for _, it in ipairs(sc.items) do
if it.name == name then return function() Spawn.click(it.b); task.wait(0.4 + (math.random()-0.5)*0.24); local s2 = Spawn.scan(); if s2 and s2.join then Spawn.click(s2.join) end end end
end
return nil
end
local function landAt(cf)
local params = RaycastParams.new()
params.FilterType = Enum.RaycastFilterType.Exclude
params.FilterDescendantsInstances = { LP.Character }
local ok, hit = pcall(function() return Workspace:Raycast(cf.Position + Vector3.new(0, 400, 0), Vector3.new(0, -900, 0), params) end)
if ok and hit then return CFrame.new(hit.Position + Vector3.new(0, 6, 0)) end
return cf + Vector3.new(0, 8, 0)
end
local used = {}
for _, v in ipairs(vs) do
local dist = me and math.floor((v.cf.Position - me.Position).Magnitude) or 0
used[v.name] = true
local born = bornBtn(v.name)
entries[#entries + 1] = { text = "TP: " .. v.name .. (v.kage and (" - " .. v.kage) or "") .. " (" .. dist .. "m)" .. (v.approx and " ~" or "") .. (v.mem and " [memoria]" or ""), cb = function()
local r = root()
if not r then note("sem personagem agora (escolha a vila primeiro)"); return end
if os.clock() - (Spawn.tpAt or -99) < 3 then note("teleporte em andamento; aguarde"); return end
Spawn.tpAt = os.clock()
Spawn.back = r.CFrame
local dest = landAt(v.cf)
local dist0 = (r.Position - dest.Position).Magnitude
-- sempre usa tween para vilas (evita reversao do anticheat)
local spd = math.max(CFG.TPSpeed or 150, 80)
if dist0 > 60 then
-- sobe primeiro para evitar colidir com coisas
local upCf = CFrame.new(r.Position + Vector3.new(0, 30, 0))
local tw0 = TweenService:Create(r, TweenInfo.new(0.4, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), { CFrame = upCf })
tw0:Play(); tw0.Completed:Wait()
task.wait(0.05 + math.random() * 0.05)
-- voa ate o destino em altura
r = root(); if not r then return end
local highDest = CFrame.new(dest.Position + Vector3.new((math.random()-0.5)*0.6, 30, (math.random()-0.5)*0.6))
local flyDist = (r.Position - highDest.Position).Magnitude
local tw1 = TweenService:Create(r, TweenInfo.new(math.max(flyDist / spd, 0.3), Enum.EasingStyle.Linear), { CFrame = highDest })
tw1:Play(); tw1.Completed:Wait()
task.wait(0.05 + math.random() * 0.05)
-- desce ate o chao
r = root(); if not r then return end
local offset = Vector3.new((math.random()-0.5)*0.6, 0, (math.random()-0.5)*0.6)
local tw2 = TweenService:Create(r, TweenInfo.new(0.5, Enum.EasingStyle.Quad, Enum.EasingDirection.In), { CFrame = dest + offset })
tw2:Play(); tw2.Completed:Wait()
else
pcall(tpTo, dest)
end
task.wait(0.3 + math.random() * 0.2)
r = root()
if r and (r.Position - v.cf.Position).Magnitude > 150 then
note("o servidor reverteu o teleporte para " .. v.name)
end
end, text2 = born and "Nascer" or nil, cb2 = born }
Spawn.cbs[v.name] = entries[#entries].cb
end
if spawnOpen then
for _, it in ipairs(sc.items) do
if not used[it.name] then
entries[#entries + 1] = { text = "(sem posicao) " .. it.name .. " - " .. tostring(it.kage or "?"), cb = function() note("posicao de " .. it.name .. " desconhecida: nasca nela e use Fixar vila aqui") end,
text2 = "Nascer", cb2 = function() Spawn.click(it.b); task.wait(0.4 + (math.random()-0.5)*0.24); local s2 = Spawn.scan(); if s2 and s2.join then Spawn.click(s2.join) end end }
end
end
end
fillList(vlist, entries)
if not quiet or #vs ~= lastVN then
note(#vs == 0 and "0 vilas achadas: use Fixar vila aqui" or (#vs .. "/4 vilas neste servidor (" .. tostring(how) .. ")" .. (#Spawn.names > 0 and (" | nomes da tela: " .. table.concat(Spawn.names, ", ")) or "")))
end
lastVN = #vs
end
refreshV = refreshVillages
addButton(pages.Teleport, "Atualizar vilas (este servidor)", function() lastV = 0; refreshVillages(false) end)
addButton(pages.Teleport, "Ir para a MINHA vila (base)", function()
lastV = 0; refreshVillages(true)
local ok, oh = pcall(HUD.overhead, LP)
local mine = ok and oh and oh.village
-- fallback: tenta ler de atributos ou tags do player
if not mine then
pcall(function()
for _, attr in pairs(LP:GetAttributes()) do
if type(attr) == "string" and #attr > 2 and #attr < 30 then
for nm in pairs(Spawn.cbs or {}) do
if smartScore(attr, { nm }) >= 0.6 or smartScore(nm, { attr }) >= 0.6 then mine = attr; break end
end
if mine then break end
end
end
end)
end
if not mine then
pcall(function()
local c = LP.Character
if c then
for _, d in ipairs(c:GetDescendants()) do
if d:IsA("StringValue") and #d.Value > 2 and #d.Value < 30 then
for nm in pairs(Spawn.cbs or {}) do
if smartScore(d.Value, { nm }) >= 0.6 or smartScore(nm, { d.Value }) >= 0.6 then mine = d.Value; break end
end
if mine then break end
end
end
end
end)
end
if not mine then note("nao consegui ler a minha vila (nome em cima da cabeca). Tente: Atualizar vilas e clique na sua vila manualmente."); return end
local bestN, bs
for nm in pairs(Spawn.cbs or {}) do
local sc = math.max(smartScore(nm, { mine }), smartScore(mine, { nm }))
if not bs or sc > bs then bestN, bs = nm, sc end
end
if bestN and bs >= 0.5 then Spawn.cbs[bestN]() else note("vila '" .. tostring(mine) .. "' nao esta na lista (clique em Atualizar vilas primeiro)") end
end)
addButton(pages.Teleport, "Voltar ao ponto anterior", function()
local r = root()
if r and Spawn.back then
local here = r.CFrame
pcall(tpTo, Spawn.back); Spawn.back = here
else note("nenhum ponto anterior guardado") end
end)
addButton(pages.Teleport, "Fixar vila aqui (se faltar alguma)", function() pinVillage(); lastV = 0; refreshVillages(true); note("vila fixada na sua posicao") end)
addButton(pages.Teleport, "Limpar vilas fixadas", function() pinVillage(true); lastV = 0; refreshVillages(true) end)
vlist = addList(pages.Teleport)
end
function Z.startSpec(p)
local cam = Workspace.CurrentCamera
local h = hum(p.Character)
if not cam or not h then note("player sem personagem"); return end
cam.CameraSubject = h
cam.CameraType = Enum.CameraType.Custom
note("👁 Observando " .. p.Name .. " — clique 'Parar de ver' para voltar")
if Z._specTarget == p then return end
Z._specTarget = p
if Z._specConn then pcall(function() Z._specConn:Disconnect() end) end
Z._specConn = RunService.RenderStepped:Connect(function()
if not Z._specTarget then
if Z._specHUD then pcall(function() Z._specHUD.Visible = false end) end
return
end
if not Z._specTarget.Parent then
Z._specTarget = nil
if Z._specHUD then pcall(function() Z._specHUD.Visible = false end) end
local hback = hum()
pcall(function()
if cam and hback then
cam.CameraSubject = hback
cam.CameraType = Enum.CameraType.Custom
end
end)
return
end
local pc = Z._specTarget.Character
if not pc or not root(pc) then return end
local h2 = hum(pc)
-- forçar CameraSubject E CameraType a cada frame (jogos resetam isso)
pcall(function()
if h2 then
if cam.CameraSubject ~= h2 then cam.CameraSubject = h2 end
if cam.CameraType ~= Enum.CameraType.Custom then cam.CameraType = Enum.CameraType.Custom end
end
end)
pcall(function()
if not Z._specHUD then
local host = gethui and gethui() or game:GetService("CoreGui")
local sg = Instance.new("ScreenGui"); sg.Name = _rn[math.random(#_rn)] .. math.random(100000,999999)
sg.DisplayOrder = math.random(8000,9999); sg.ResetOnSpawn = false
pcall(function() sg.Parent = host end)
if not sg.Parent then sg.Parent = LP:WaitForChild("PlayerGui") end
local fr = Instance.new("Frame", sg); fr.Size = UDim2.new(0.32, 0, 0, 42)
fr.Position = UDim2.new(0.34, 0, 0, 6); fr.BackgroundColor3 = Color3.fromRGB(12,12,22)
fr.BackgroundTransparency = 0.2; fr.BorderSizePixel = 0
Instance.new("UICorner", fr).CornerRadius = UDim.new(0, 10)
local stroke = Instance.new("UIStroke", fr); stroke.Color = Color3.fromRGB(80,80,160); stroke.Thickness = 1; stroke.Transparency = 0.5
local tl = Instance.new("TextLabel", fr); tl.Size = UDim2.new(1, -12, 1, 0)
tl.Position = UDim2.new(0, 6, 0, 0); tl.BackgroundTransparency = 1
tl.TextColor3 = Color3.fromRGB(220,220,255); tl.TextScaled = true
tl.Font = Enum.Font.GothamBold; tl.Name = _rn[math.random(#_rn)]
Z._specHUD = fr; Z._specHUDLabel = tl; Z._specSG = sg
end
Z._specHUD.Visible = true
local tp = Z._specTarget
local shp, smx = 0, 1
pcall(function() shp = math.floor(h2.Health); smx = math.floor(h2.MaxHealth) end)
local sek, sen = Core.playerEyeKind(tp)
local seyeTxt = sek and (" " .. (Core.EICON[sek] or "👁") .. Core.eyeLabel(sek, sen)) or ""
local sweapon = ""
pcall(function() local t = pc:FindFirstChildOfClass("Tool"); if t then sweapon = " ⚔" .. t.Name end end)
local sok, soh = pcall(HUD.overhead, tp)
local svila = (sok and soh and soh.village) and soh.village or "?"
local shpPct = math.floor(shp / math.max(smx, 1) * 100)
local sstatus = shpPct < 35 and "🔴" or (shpPct < 70 and "🟡" or "🟢")
local sdist = ""
pcall(function() local mr = root(); if mr and root(pc) then sdist = " " .. math.floor((root(pc).Position - mr.Position).Magnitude) .. "m" end end)
local sage = ""
pcall(function() sage = " " .. Z.ageOf(tp) end)
local sdir = ""
pcall(function()
local mr = root(); local pr = root(pc)
if mr and pr then sdir = " " .. Z.dirText(mr, pr.Position) end
end)
local scombat = ""
pcall(function() if h2 and h2.Health < h2.MaxHealth * 0.95 then scombat = " ⚔COMBAT" end end)
Z._specHUDLabel.Text = "👁 " .. tp.Name .. " " .. sstatus .. " " .. shp .. "/" .. smx .. " [" .. svila .. "]" .. sage .. seyeTxt .. sweapon .. sdist .. sdir .. scombat
end)
end)
end
addHeader(pages.Teleport, "Players")
tpToPlayer = function(p)
local r = root(); local t = root(p.Character)
if not (r and t) then note("player sem personagem"); return end
local dest = t.CFrame * CFrame.new((math.random()-0.5)*2, 0, 3 + math.random()*2)
local dist0 = (r.Position - dest.Position).Magnitude
Spawn.back = r.CFrame
-- usa velocidade limitada a 45 studs/s (walkspeed normal = 16, correndo ~32-48)
local spd = math.clamp(CFG.TPSpeed or 45, 30, 50)
if dist0 > 200 then
-- muito longe: tween lento em 2 fases (sobe + voa rente ao chao)
local upH = 8 + math.random()*4
local upCf = CFrame.new(r.Position + Vector3.new(0, upH, 0))
local tw0 = TweenService:Create(r, TweenInfo.new(0.5 + math.random()*0.2, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), { CFrame = upCf })
tw0:Play(); tw0.Completed:Wait()
task.wait(0.05 + math.random()*0.05)
r = root(); t = root(p.Character)
if not (r and t) then return end
local nearDest = t.CFrame * CFrame.new((math.random()-0.5)*3, upH, 8 + math.random()*4)
local flyDist = (r.Position - nearDest.Position).Magnitude
local tw1 = TweenService:Create(r, TweenInfo.new(math.max(flyDist / spd, 1.5) + math.random()*0.3, Enum.EasingStyle.Linear), { CFrame = nearDest })
tw1:Play(); tw1.Completed:Wait()
task.wait(0.05 + math.random()*0.05)
-- desce ate o player
r = root(); t = root(p.Character)
if not (r and t) then return end
local finalDest = t.CFrame * CFrame.new((math.random()-0.5)*2, 0, 3 + math.random()*2)
local tw2 = TweenService:Create(r, TweenInfo.new(0.6 + math.random()*0.3, Enum.EasingStyle.Quad, Enum.EasingDirection.In), { CFrame = finalDest })
tw2:Play(); tw2.Completed:Wait()
elseif dist0 > 14 then
-- medio: usa tpTo (tween interno)
pcall(tpTo, dest)
else
-- perto: caminhada natural
local h = hum(); if h then h:MoveTo(dest.Position) end
end
note("teleportado ate " .. p.Name)
end
addButton(pages.Teleport, "Atualizar players", function()
local entries = {}
local me = root()
for _, p in ipairs(Players:GetPlayers()) do
if p ~= LP then
local dist = ""
if me and root(p.Character) then dist = " (" .. math.floor((root(p.Character).Position - me.Position).Magnitude) .. "m)" end
local ok2, oh = pcall(HUD.overhead, p)
local info = (ok2 and oh and oh.village) and (" [" .. oh.village .. "]") or ""
local ek, en = Core.playerEyeKind(p)
local eyeInfo = ek and (" " .. (Core.EICON[ek] or "👁") .. Core.eyeLabel(ek, en)) or ""
entries[#entries + 1] = { text = "TP: " .. p.Name .. info .. eyeInfo .. dist, cb = function()
tpToPlayer(p)
end, text2 = "Ver", cb2 = function() Z.startSpec(p) end }
end
end
if me then table.sort(entries, function(a, b) return a.text < b.text end) end
fillList(Z.plist, entries)
note(#entries .. " players")
end)
Z.plist = addList(pages.Teleport)
addButton(pages.Teleport, "🔙 Parar de ver (camera normal)", function()
Z._specTarget = nil
if Z._specConn then pcall(function() Z._specConn:Disconnect() end); Z._specConn = nil end
if Z._specHUD then pcall(function() Z._specHUD.Visible = false end) end
local cam, h = Workspace.CurrentCamera, hum()
if cam and h then cam.CameraSubject = h end
note("Camera voltou ao normal")
end)
addHeader(pages.Teleport, "👁 Espectador")
addButton(pages.Teleport, "👁 Escolher jogador para observar", function()
local entries = {}
local me = root()
for _, p in ipairs(Players:GetPlayers()) do
if p ~= LP and p.Character and root(p.Character) then
local dist = me and math.floor((root(p.Character).Position - me.Position).Magnitude) or 0
local ok2, oh = pcall(HUD.overhead, p)
local vila = (ok2 and oh and oh.village) and oh.village or "?"
local hp, maxhp, hf = 0, 1, 1
pcall(function() local h = hum(p.Character); if h then hp = math.floor(h.Health); maxhp = math.floor(h.MaxHealth); hf = h.Health / math.max(h.MaxHealth, 1) end end)
local ek, en = Core.playerEyeKind(p)
local eyeTxt = ek and (" " .. (Core.EICON[ek] or "👁") .. Core.eyeLabel(ek, en)) or ""
local weapon = ""
pcall(function() local t = p.Character:FindFirstChildOfClass("Tool"); if t then weapon = " ⚔" .. t.Name end end)
local status = hf < 0.35 and "🔴" or (hf < 0.7 and "🟡" or "🟢")
entries[#entries + 1] = { text = status .. " " .. p.Name .. " [" .. vila .. "]" .. eyeTxt .. weapon .. " " .. dist .. "m",
cb = function()
Z.startSpec(p)
end }
end
end
if me then table.sort(entries, function(a, b) return a.text < b.text end) end
fillList(Z.specList, entries)
note(#entries .. " jogadores no servidor")
end)
Z.specList = addList(pages.Teleport)
addHeader(pages.Teleport, "Olhos no mapa")
addButton(pages.Teleport, "Escanear olhos caidos", function()
local r, cands, entries = root(), eyeCandidates(), {}
local sorted = {}
for _, c in ipairs(cands) do sorted[#sorted + 1] = c end
if r then table.sort(sorted, function(a, b) return (a.part.Position - r.Position).Magnitude < (b.part.Position - r.Position).Magnitude end) end
for _, c in ipairs(sorted) do
local dist = r and math.floor((c.part.Position - r.Position).Magnitude) or 0
entries[#entries + 1] = { text = (c.ok and "" or "(x) ") .. c.name .. " " .. dist .. "m" .. (c.rank and (" #" .. c.rank) or ""), cb = function()
tpTo(c.part.CFrame + Vector3.new(0, 4, 0))
end, text2 = "Pegar", cb2 = function() pickup(c.inst) end }
end
fillList(Z.elist, entries)
note(#entries == 0 and "0 olhos no mapa (ajuste CFG.EyePatterns)" or (#entries .. " olhos; (x) = recusado pelo filtro"))
end)
Z.elist = addList(pages.Teleport)
addHeader(pages.Teleport, "Ponto seguro")
addButton(pages.Teleport, "Definir ponto seguro aqui", function()
local r = root()
if r then CFG.SafePoint = r.CFrame; refreshUI(); note("Ponto seguro salvo") end
end)
addButton(pages.Teleport, "Ir ao ponto seguro", function()
if CFG.SafePoint then tpTo(CFG.SafePoint) else note("defina o ponto seguro primeiro") end
end)
addHeader(pages.Legado, "Esconder e esperar a idade alvo"); togglesFor("Legado")
addInput(pages.Legado, "Metas: itens que voce quer ter (ex.: rinnegan, samehada)", function() return listText(CFG.Goals) end,
function(t) CFG.Goals = csv(t); refreshUI() end)
addSlider(pages.Legado, "Idade alvo (anos)", 20, 200, function() return CFG.TargetAge end, function(v) CFG.TargetAge = v end)
addSwitch(pages.Legado, "Na idade alvo: ir ao ponto mais longe de players e fugir se chegarem perto", function() return CFG.LegacyAway end, function(v) CFG.LegacyAway = v end)
addSwitch(pages.Bosses, "Boss: 1 teleporte e flutuar acima dele atacando", function() return CFG.BossHover end, function(v) CFG.BossHover = v; if not v then Z.hoverStop() end end)
addSlider(pages.Bosses, "Altura acima do boss (studs)", 4, 40, function() return CFG.HoverH end, function(v) CFG.HoverH = v end)
addSlider(pages.Legado, "Fugir quando player chegar a (studs)", 30, 300, function() return CFG.AwayDist end, function(v) CFG.AwayDist = v end)
addSlider(pages.Legado, "Profundidade (studs)", 20, 200, function() return CFG.HideDepth end, function(v) CFG.HideDepth = v end)
addHeader(pages.Legado, "Salvar personagem (so com a sua autorizacao)")
addButton(pages.Legado, "Gravar acao de salvar (faca 1x em 6s)", function() Z.learnSave(6) end)
addSwitch(pages.Legado, "Autorizar salvar sozinho (so esta sessao)", function() return CFG.AutoSaveAuthorized end,
function(v) CFG.AutoSaveAuthorized = v; note(v and "Salvar automatico AUTORIZADO nesta sessao" or "Salvar automatico desligado") end)
addButton(pages.Legado, "Salvar personagem agora (manual)", function() doSave() end)
do
local jobName, jlist = "", nil
local function refreshJobs()
local entries = {}
for _, n in ipairs(Job.known()) do entries[#entries + 1] = { text = "Virar: " .. n, cb = function() Job.switch(n) end } end
if jlist then fillList(jlist, entries) end
end
addHeader(pages.Jobs, "Trabalhos do jogo")
addButton(pages.Jobs, "Trabalho atual: ? (clique p/ atualizar)", function(b)
pcall(Z.autodetect)
b.Text = "Trabalho atual: " .. tostring(Job.current() or "?") .. " (clique p/ atualizar)"
refreshJobs()
end)
addInput(pages.Jobs, "Nome do trabalho (ex.: Lenhador / Lumberjack)", function() return jobName end, function(t) jobName = t end)
addButton(pages.Jobs, "Virar este trabalho", function() Job.switch(jobName) end)
addButton(pages.Jobs, "Gravar troca (troque na mao em 6s)", function() Job.record(jobName, 6) end)
addInput(pages.Jobs, "Lista de trabalhos do jogo (virgula)", function() return listText(CFG.JobNames) end,
function(t) CFG.JobNames = csv(t); refreshJobs() end)
addButton(pages.Jobs, "Atualizar lista de trabalhos", refreshJobs)
jlist = addList(pages.Jobs)
addSwitch(pages.Jobs, "Trocar de trabalho sozinho p/ cada funcao", function() return CFG.AutoJob end, function(v) CFG.AutoJob = v end)
addInput(pages.Jobs, "Trabalho por funcao (ex.: farm_wood=Lenhador, kill=Guerreiro)", function()
local t = {}
for k, v in pairs(CFG.JobFor) do t[#t + 1] = k .. "=" .. v end
table.sort(t); return table.concat(t, ", ")
end, function(t)
CFG.JobFor = {}
for _, kv in ipairs(csv(t)) do
local k, v = string.match(kv, "^%s*([%w_]+)%s*=%s*(.-)%s*$")
if k and v and v ~= "" then CFG.JobFor[k] = v end
end
end)
addButton(pages.Jobs, "Analisar trabalho necessario por funcao", Job.analyze)
addButton(pages.Jobs, "Esquecer trocas gravadas", function() Job.forget(); refreshJobs() end)
end
function Job.diagnose()
local function yn(v) return v and "OK" or "-" end
local vs = scanVillages()
local L = {
"ataque: " .. (CFG.AttackRemote and "remote aprendido" or "Tool/click M1 (aprende o remote sozinho ao atacar)"),
"idade: " .. ((CFG.AgeAttribute or CFG.AgeResolver) and "leitor" or "texto sobre a cabeca (fallback)"),
"familia/gene: " .. yn(CFG.GeneReader), "chakra: " .. yn(CFG.ChakraReader) .. "  tecla recarga: " .. tostring(CFG.ChargeKey),
"trabalho atual: " .. tostring(Job.current() or "?") .. "  trocas gravadas: " .. #Job.known(),
"bolsa de olhos: " .. (Z.hasBag() and "tenho" or "nao tenho") .. "  craft: " .. ((CFG.EyeBagCraft or bag.r) and "gravado" or "tentara bancada"),
"salvar personagem: " .. ((CFG.SaveCharacter or saveAct.r) and "gravado" or "NAO gravado"),
"vilas: " .. #vs .. "/4", "olhos no mapa: " .. #eyeCandidates(),
"executor: hook=" .. yn(hookmetamethod) .. " touch=" .. yn(firetouchinterest) .. " prompt=" .. yn(fireproximityprompt)
.. " click=" .. yn(fireclickdetector) .. " arquivos=" .. yn(writefile) .. " clip=" .. yn(setclipboard),
"executor2: nome=" .. tostring(identifyexecutor and select(1, identifyexecutor()) or "?") .. " conexoes=" .. yn(getconnections)
.. " firesignal=" .. yn(firesignal) .. " gethui=" .. yn(gethui) .. " newcclosure=" .. yn(newcclosure)
.. " teclado/mouse virtual=" .. (pcall(function() return _VIM.SendKeyEvent end) and "OK" or "-")
.. " toque=" .. tostring(game:GetService("UserInputService").TouchEnabled) .. " teclado=" .. tostring(game:GetService("UserInputService").KeyboardEnabled),
}
local txt = table.concat(L, "\n")
-- diagnostico log removed
if setclipboard then pcall(setclipboard, txt) end
note("Diagnostico no console/clipboard")
end
addHeader(pages.Combate, "Ataque por baixo da terra")
addSwitch(pages.Combate, "Atacar de baixo da terra (desligado por padrao)", function() return CFG.UndergroundAttack end,
function(v) CFG.UndergroundAttack = v; if not v and UG.release then UG.release() end end)
addSlider(pages.Combate, "Profundidade embaixo do alvo (studs)", 10, 120, function() return CFG.AttackDepth end, function(v) CFG.AttackDepth = v end)
addSlider(pages.Combate, "Tempo em cima do alvo por golpe (ms)", 50, 300, function() return CFG.SurfaceTime * 1000 end, function(v) CFG.SurfaceTime = v / 1000 end)
addHeader(pages.Bosses, "Bosses spawnados")
Z.addToggle(pages.Bosses, byId.bosswatch)
do
local sw, knob
sw, knob = switchRow(pages.Bosses, "ESP de bosses/NPCs", function()
setFeature(byId.esp_npc, not byId.esp_npc.on); paintSwitch(sw, knob, byId.esp_npc.on); pcall(refreshUI)
end, "Marca bosses com nome certo, errado ou desconhecido")
paintSwitch(sw, knob, byId.esp_npc.on)
Core.ui2 = Core.ui2 or {}
Core.ui2[#Core.ui2 + 1] = { sw = sw, knob = knob, get = function() return byId.esp_npc.on end }
end
addSwitch(pages.Bosses, "Avisar quando um boss aparecer", function() return CFG.BossAlert end, function(v) CFG.BossAlert = v end); Z.keep(pages.Bosses)
addSwitch(pages.Bosses, "Achar boss de nome desconhecido (vida alta)", function() return CFG.BossHeur end, function(v) CFG.BossHeur = v; Z.Boss.cache = setmetatable({}, { __mode = "k" }) end)
addSlider(pages.Bosses, "Vida minima p/ boss desconhecido", 200, 20000, function() return CFG.BossMinHP end, function(v) CFG.BossMinHP = v; Z.Boss.cache = setmetatable({}, { __mode = "k" }) end)
local blist
function Z.bossRefresh(quiet)
if not blist then return end
local arr, entries, cnt = Z.Boss.scan(), {}, {}
local me = root()
for _, b in ipairs(arr) do
cnt[b.label] = (cnt[b.label] or 0) + 1
local rt = root(b.m)
local where = rt and string.format("%dm %s (%d, %d, %d)", b.dist, me and Z.dirText(me, rt.Position) or "", rt.Position.X, rt.Position.Y, rt.Position.Z) or (b.dist .. "m")
entries[#entries + 1] = { text = "SPAWNADO: " .. b.label .. (b.name ~= b.label and (" (" .. b.name .. ")") or "") .. "  " .. b.hp .. "/" .. b.max .. "  " .. where,
cb = function() local r2 = root(b.m); if r2 then pcall(tpTo, r2.CFrame * CFrame.new((math.random()-0.5)*3, 3, 14 + math.random()*3)) else note("boss sumiu") end end,
text2 = "Atacar", cb2 = function() if b.m.Parent then attack(b.m) end end }
end
local names = {}
for _, d in ipairs(Z.BossDefs) do
if not cnt[d.label] then entries[#entries + 1] = { text = d.label .. ": nao spawnado", cb = function() end } end
names[#names + 1] = d.label .. " x" .. (cnt[d.label] or 0)
end
fillList(blist, entries)
if not quiet then note(#arr == 0 and ("nenhum boss agora | " .. table.concat(names, ", ")) or (#arr .. " boss(es) | " .. table.concat(names, ", "))) end
end
function Z.eyeBossPreset()
local ids = { "esp_eyes", "esp_npc", "bosswatch" }
local all = true
for _, id in ipairs(ids) do if not byId[id].on then all = false end end
CFG.EyeEspAlert = true; CFG.BossAlert = true
for _, id in ipairs(ids) do setFeature(byId[id], not all) end
pcall(refreshUI)
note(all and "olhos + bosses: desligado" or "olhos + bosses: ligado (ESP e avisos)")
end
addButton(pages.Bosses, "Ligar/desligar olhos + bosses (ESP e avisos)", function() Z.eyeBossPreset() end); Z.keep(pages.Bosses)
addButton(pages.Bosses, "Ir ao boss mais perto", function()
local b = Z.Boss.scan()[1]
local rt = b and root(b.m)
if rt then pcall(tpTo, rt.CFrame * CFrame.new((math.random()-0.5)*3, 3, 14 + math.random()*3)); note("indo: " .. b.label) else note("nenhum boss spawnado agora") end
end); Z.keep(pages.Bosses)
addButton(pages.Bosses, "Atualizar lista de bosses agora", function() Z.bossRefresh(false) end); Z.keep(pages.Bosses)
blist = addList(pages.Bosses)
addHeader(pages.Bosses, "Como identifica")
mk("TextLabel", { Size = UDim2.new(1, -6, 0, 64), BackgroundColor3 = T.item, BorderSizePixel = 0, TextWrapped = true,
TextXAlignment = Enum.TextXAlignment.Left, TextYAlignment = Enum.TextYAlignment.Top, TextColor3 = T.muted, Font = Enum.Font.Gotham, TextSize = 12,
Text = "  Compara o nome, o nome exibido, textos e itens do NPC com Kisame, Zabuza e Madara (aceita erros de escrita). Se nada casar, marca como Boss? quando a vida maxima passa do limite acima." }, pages.Bosses)
addHeader(pages.Guiado, "Aimbot")
addSwitch(pages.Guiado, "Aimbot (todos os ataques miram no alvo abaixo)", function() return CFG.AimOn end, function(v)
CFG.AimOn = v
if v then
if not Guide.on then Guide.aimStarted = true; setFeature(byId.guide, true) end
Guide.tAt = 0; local t = Guide.find()
note(t and ("aimbot em: " .. t.Name) or "aimbot ligado, mas nenhum jogador encontrado")
elseif Guide.aimStarted then Guide.aimStarted = false; setFeature(byId.guide, false) end
end)
addInput(pages.Guiado, "Nome do jogador (vazio = o mais perto)", function() return CFG.AimName or "" end, function(v) CFG.AimName = v; Guide.tAt = 0 end)
addButton(pages.Guiado, "Mirar em: " .. (CFG.AimPart == "head" and "cabeca" or "tronco") .. " (alternar)", function(b)
CFG.AimPart = (CFG.AimPart == "head") and "root" or "head"
b.Text = "Mirar em: " .. (CFG.AimPart == "head" and "cabeca" or "tronco") .. " (alternar)"
end)
addSlider(pages.Guiado, "Suavizar a camera (0 = instantaneo)", 0, 90, function() return CFG.AimSmooth * 100 end, function(v) CFG.AimSmooth = v / 100 end)
addSlider(pages.Guiado, "Campo de visao do aimbot (graus, 0 = todos)", 0, 180, function() return CFG.AimFov end, function(v) CFG.AimFov = v end)
addSlider(pages.Guiado, "Velocidade do projetil (0 = ignorar)", 0, 500, function() return CFG.AimProj end, function(v) CFG.AimProj = v end)
addSwitch(pages.Guiado, "So alvos sem parede no meio", function() return CFG.AimVisible end, function(v) CFG.AimVisible = v end)
addSwitch(pages.Guiado, "Manter o alvo (nao ficar trocando)", function() return CFG.AimSticky end, function(v) CFG.AimSticky = v end)
addButton(pages.Guiado, "Mostrar alvo do aimbot", function()
local t = Guide.find()
note(t and ("alvo: " .. t.Name) or "nenhum jogador encontrado (confira o nome / alcance)")
end)
addHeader(pages.Guiado, "Teleguiado: jutsus e golpes")
addSwitch(pages.Guiado, "Quando o SCRIPT ataca", function() return CFG.GuideScript end, function(v) CFG.GuideScript = v end)
addSwitch(pages.Guiado, "Quando EU uso jutsu/golpe (teclas e clique)", function() return CFG.GuideManual end, function(v) CFG.GuideManual = v end)
addSwitch(pages.Guiado, "Mouse.Hit/Target apontam pro alvo", function() return CFG.GuideMouse end, function(v) CFG.GuideMouse = v end)
addSwitch(pages.Guiado, "Remotes de ataque recebem a posicao do alvo", function() return CFG.GuideArgs end, function(v) CFG.GuideArgs = v end)
addSwitch(pages.Guiado, "Camera segue o alvo no ataque", function() return CFG.GuideCamera end, function(v) CFG.GuideCamera = v end)
addButton(pages.Guiado, "Alvo: " .. (CFG.GuidePick == "near" and "mais perto de mim" or "mais perto da mira") .. " (alternar)", function(b)
CFG.GuidePick = (CFG.GuidePick == "near") and "aim" or "near"
b.Text = "Alvo: " .. (CFG.GuidePick == "near" and "mais perto de mim" or "mais perto da mira") .. " (alternar)"
end)
addSlider(pages.Guiado, "Alcance (studs)", 50, 800, function() return CFG.GuideRange end, function(v) CFG.GuideRange = v end)
addSlider(pages.Guiado, "Antecipar movimento (ms)", 0, 400, function() return CFG.GuideLead * 1000 end, function(v) CFG.GuideLead = v / 1000 end)
addButton(pages.Guiado, "Mostrar alvo atual", function()
Guide.tAt = 0
local t = Guide.pick()
note(t and ("alvo: " .. t.Name) or "nenhum alvo no alcance")
end)
addHeader(pages.Debug, "Descoberta de dados do jogo")
do
local box = mk("TextBox", { Size = UDim2.new(1, -6, 0, 170), BackgroundColor3 = T.panel, TextColor3 = T.text,
Font = Enum.Font.Code, TextSize = 11, TextXAlignment = Enum.TextXAlignment.Left, TextYAlignment = Enum.TextYAlignment.Top,
TextWrapped = true, ClearTextOnFocus = false, MultiLine = true,
Text = "Use os botoes abaixo: estado, erros, historico, conflitos, desempenho, exportar." }, pages.Debug)
round(box, 8)
pcall(function() box.TextEditable = false end)
function Core.mem() local ok, v = pcall(function() return collectgarbage("count") end); return (ok and tonumber(v)) or 0 end
function Core.modules()
local up = os.clock() - Core.t0
local L = { string.format("uptime %ds | fps %.0f | mem %.0f KB | parar apos %d erros", up, Core.fps, Core.mem(), CFG.ErrStop or 12),
string.format("flags: stealthPausa=%s cacaOcupada=%s fugaOcupada=%s subsolo=%s vilasLeitor=%s ataquesBloqueados=%d",
tostring(stealthPaused), tostring(huntBusy), tostring(retreatBusy), tostring(UG.isOn and UG.isOn() or false), tostring(Spawn.on), Core.blocked or 0) }
for _, f in ipairs(features) do
local pf = Core.perf[f.id]
L[#L + 1] = string.format("%-13s %s erros=%d rotinas=%d passos=%d media=%.1fms", f.id, f.on and "ON " or "off",
f.errs or 0, f.thr or 0, pf and pf.n or 0, pf and pf.n > 0 and (pf.total / pf.n * 1000) or 0)
end
return table.concat(L, "\n")
end
function Core.errors()
if #Core.errs == 0 then return "nenhum erro registrado (isso nao quer dizer que funcionou: use 'Por que nada acontece?' na aba Inicio)\n\n" .. Z.whyText() end
local L = {}
for i = #Core.errs, math.max(1, #Core.errs - 24), -1 do
local e = Core.errs[i]
L[#L + 1] = string.format("[%7.1fs] %s: %s\n   ligadas: %s", e.t, e.id, e.msg, e.active ~= "" and e.active or "(nenhuma)")
end
return table.concat(L, "\n")
end
function Core.history()
if #Core.hist == 0 then return "sem eventos" end
local L = {}
for i = math.max(1, #Core.hist - 59), #Core.hist do L[#L + 1] = Core.hist[i] end
return table.concat(L, "\n")
end
function Core.conflicts()
local on, L = {}, {}
for _, f in ipairs(features) do if f.on then on[f.id] = true end end
local names = {}
for _, id in ipairs({ "kill", "pvp", "boss", "eyes", "eyelevel", "autojutsu" }) do if on[id] then names[#names + 1] = id end end
if #names > 1 then L[#L + 1] = "varias rotinas de combate ligadas (" .. table.concat(names, ", ") .. "): a trava deixa um alvo por vez" end
if on.fly and CFG.UndergroundAttack and #names > 0 then L[#L + 1] = "voar + ataque subterraneo: os dois movem o personagem" end
if on.genes then
for id in pairs(AUTO) do if on[id] and id ~= "genes" then L[#L + 1] = "genes mata o personagem e " .. id .. " esta ligado: desligue um" end end
end
if on.stealth and on.legacy then L[#L + 1] = "stealth + legado: os dois controlam a posicao (subsolo)" end
if UG.isOn and UG.isOn() and #names == 0 and not on.eyewatch then L[#L + 1] = "subsolo ativo sem combate ligado (libera sozinho em 4s)" end
if huntBusy and not on.eyewatch then L[#L + 1] = "caca marcada como ocupada, mas o aviso/caca esta desligado (estado preso)" end
if stealthPaused and not on.stealth then L[#L + 1] = "pausa de stealth presa com stealth desligado" end
if retreatBusy and not on.retreat then L[#L + 1] = "fuga marcada como ocupada com a fuga desligada (estado preso)" end
for _, f in ipairs(features) do
if (f.thr or 0) > 1 and f.on then L[#L + 1] = f.id .. ": " .. f.thr .. " rotinas simultaneas (duplicada)" end
if (f.thr or 0) > 0 and not f.on then L[#L + 1] = f.id .. ": desligada mas ainda com " .. f.thr .. " rotina(s) a encerrar" end
end
if (Core.blocked or 0) > 0 then L[#L + 1] = "trava de combate bloqueou " .. Core.blocked .. " ataque(s) a um segundo alvo" end
return #L == 0 and "nenhum conflito detectado" or table.concat(L, "\n")
end
function Core.perfText()
local up = math.max(os.clock() - Core.t0, 1)
local arr, tot = {}, 0
for id, pf in pairs(Core.perf) do arr[#arr + 1] = { id, pf }; tot += pf.total end
table.sort(arr, function(a, b) return a[2].total > b[2].total end)
local L = { string.format("custo total dos passos: %.1f ms/s | fps %.0f | mem %.0f KB", tot / up * 1000, Core.fps, Core.mem()) }
L[#L + 1] = string.format("teleportes: %d feitos, %d evitados (ja no lugar / repetidos)", CFG.tpS.n, CFG.tpS.skip)
for _, e in ipairs(arr) do
local pf = e[2]
L[#L + 1] = string.format("%-13s passos/s=%.1f media=%.1fms max=%.1fms", e[1], pf.n / up, pf.total / math.max(pf.n, 1) * 1000, pf.max * 1000)
end
return table.concat(L, "\n")
end
function Core.show(txt) box.Text = txt end
function Core.export()
local txt = table.concat({ "== MODULOS ==", Core.modules(), "== ERROS ==", Core.errors(), "== CONFLITOS ==", Core.conflicts(),
"== DESEMPENHO ==", Core.perfText(), "== HISTORICO ==", Core.history() }, "\n")
local where = {}
if setclipboard and pcall(setclipboard, txt) then where[#where + 1] = "area de transferencia" end
local _logFile = "rc_" .. tostring(game.PlaceId) .. "_l.txt"
if writefile and pcall(writefile, _logFile, txt) then where[#where + 1] = _logFile end
Core.show(txt)
note("logs exportados: " .. (#where > 0 and table.concat(where, " + ") or "so no console (executor sem clipboard/arquivo)"))
end
addHeader(pages.Debug, "Diagnostico interno")
addButton(pages.Debug, "Estado dos modulos", function() Core.show(Core.modules()) end)
addButton(pages.Debug, "Registro de erros", function() Core.show(Core.errors()) end)
addButton(pages.Debug, "Historico de execucoes", function() Core.show(Core.history()) end)
addButton(pages.Debug, "Conflitos", function() Core.show(Core.conflicts()) end)
addButton(pages.Debug, "Desempenho", function() Core.show(Core.perfText()) end)
addButton(pages.Debug, "Exportar logs (clipboard + arquivo)", Core.export)
end
addButton(pages.Debug, "Diagnostico geral (o que esta configurado / fallback)", Job.diagnose)
addSwitch(pages.Debug, "Camera mira o alvo ao atacar", function() return CFG.AimCamera end, function(v) CFG.AimCamera = v end)
addSwitch(pages.Debug, "Aceitar nomes aproximados se nada casar", function() return CFG.AutoRelax end, function(v) CFG.AutoRelax = v end)
addButton(pages.Debug, "Dump (remotes/atributos/GUI)", dump)
addButton(pages.Debug, "Listar players com olho raro agora", function()
local l = byId.eyewatch.scan()
-- eye rank log removed
note(#l .. " player(s) com Rinnegan/Mangekyo (console tem detalhes)")
end)
addButton(pages.Debug, "Analisar nomes do mapa (melhor combinacao)", function() Z.analyzeNames(false) end)
addButton(pages.Debug, "Adotar nomes parecidos achados", function() Z.analyzeNames(true) end)
addButton(pages.Debug, "Categoria p/ aprender: " .. Z.learnCatLabel().label, function(b)
Z.learnCatI += 1; b.Text = "Categoria p/ aprender: " .. Z.learnCatLabel().label
end)
addButton(pages.Debug, "Associar item na mao / mais perto a categoria", Z.learnNear)
addButton(pages.Debug, "Esquecer nomes aprendidos", Z.forgetNames)
addSlider(pages.Debug, "Rigor da comparacao de nomes %", 50, 95, function() return CFG.FuzzyMin * 100 end,
function(v) CFG.FuzzyMin = v / 100 end)
addButton(pages.Debug, "Remote log: off", function(b)
Z.setRemoteLog(not logOn); b.Text = "Remote log: " .. (logOn and "ON" or "off")
end)
addButton(pages.Debug, "Auto-detectar idade / familia", Z.autodetect)
pcall(Z.autodetect)
addHeader(pages.Debug, "Utilidades"); togglesFor("Debug")
function Z.setTheme(name)
local th = Z.THEMES[name] or Z.THEMES.Doom
T.accent, T.accent2 = th[1], th[2]
CFG.Theme = Z.THEMES[name] and name or "Doom"
for _, a in ipairs(accents) do pcall(function() a.inst[a.prop] = T[a.which] end) end
for _, fn in ipairs(accentFns) do pcall(fn) end
Z.setTab(curTab); refreshUI()
end
addButton(pages.Debug, "Tema: " .. tostring(CFG.Theme) .. " (clique p/ trocar)", function(b)
local idx = 1
for i, n in ipairs(Z.THEME_ORDER) do if n == CFG.Theme then idx = i end end
local nxt = Z.THEME_ORDER[idx % #Z.THEME_ORDER + 1]
Z.setTheme(nxt); b.Text = "Tema: " .. nxt .. " (clique p/ trocar)"
end)
addSlider(pages.Debug, "Escala da interface %", 60, 140, function() return CFG.UIScale * 100 end,
function(v) CFG.UIScale = v / 100; Z.uiscale.Scale = v / 100 end)
end
addButton(pages.Debug, "Salvar config", Z.saveCfg)
addButton(pages.Debug, "Carregar config", function() Z.loadCfg(false) end)
function Z.unload()
pcall(Z.saveCfg)
for _, f in ipairs(features) do setFeature(f, false) end
logOn = false; learning = false; Spawn.on = false; Guide.on = false; CFG.AimOn = false
pcall(UG.release); Core.lock = {}
Z.espClear(); nespClear(); iespClear(); eespClear()
for _, c in ipairs(conns) do c:Disconnect() end
local cam, h = Workspace.CurrentCamera, hum()
if cam and h then cam.CameraSubject = h end
toastFn = nil
pcall(game.Destroy, gui)
end
local function panic()
for _, f in ipairs(features) do pcall(setFeature, f, false); f.request_off = false end
CFG.AimOn = false; Guide.aimStarted = false; CFG.HuntEyes = false; CFG.GuideManual = false
Guide.on = false; logOn = false; learning = false; Spawn.on = false
pcall(UG.release); Core.lock = {}; Core.event("PARAR TUDO")
stealthPaused = false; huntBusy = false; retreatBusy = false
pcall(Z.hoverStop)
pcall(function() if legacy and legacy.bv then legacy.bv:Destroy(); legacy.bv = nil end end)
pcall(Z.espClear); pcall(nespClear); pcall(iespClear); pcall(eespClear)
-- limpa BodyForce residuais e reseta PlatformStand
pcall(function()
local c = LP.Character
if c then
for _, d in ipairs(c:GetDescendants()) do
if d:IsA(_BV) or d:IsA(_BG) or d:IsA(_BP) then
pcall(function() d:Destroy() end)
end
end
end
end)
local cam, h = Workspace.CurrentCamera, hum()
if h then pcall(function() h.PlatformStand = false end) end
if cam and h then cam.CameraSubject = h end
pcall(refreshUI)
note("PARADO: todas as funcoes desligadas")
end
addButton(pages.Debug, "PARAR TUDO (desliga todas as funcoes)", panic)
do
local pg = pages.Inicio
Core.ui2 = Core.ui2 or {}
local function quick(text, get, set, desc)
local sw, knob
sw, knob = switchRow(pg, text, function() set(not get()); paintSwitch(sw, knob, get()); pcall(refreshUI) end, desc)
paintSwitch(sw, knob, get())
Core.ui2[#Core.ui2 + 1] = { sw = sw, knob = knob, get = get }
end
local function feat(id, text)
local f = byId[id]
if f then quick(text, function() return f.on end, function() setFeature(f, not f.on) end, DESC[id]) end
end
local card = mk("TextLabel", { Size = UDim2.new(1, -6, 0, 58), BackgroundColor3 = T.panel, BorderSizePixel = 0, TextWrapped = true,
TextXAlignment = Enum.TextXAlignment.Left, TextYAlignment = Enum.TextYAlignment.Center, TextColor3 = T.text,
Font = Enum.Font.GothamMedium, TextSize = 12, Text = "  ⏳ carregando estado..." }, pg)
mk("UIPadding", { PaddingLeft = UDim.new(0, 8), PaddingRight = UDim.new(0, 8), PaddingTop = UDim.new(0, 4), PaddingBottom = UDim.new(0, 4) }, card)
round(card, 8)
A(mk("UIStroke", { Color = T.accent, Thickness = 1, Transparency = 0.5 }, card), "Color")
local acc = 0
conns[#conns + 1] = RS.Heartbeat:Connect(function(dt)
acc += dt
if acc < 1.5 or not card.Visible then return end
acc = 0
local n, nm = 0, {}
for _, f in ipairs(features) do if f.on then n += 1; if #nm < 3 then nm[#nm + 1] = f.label end end end
local eyes = Core.eyeSum and Core.eyeSum.nearest
local aim = CFG.AimOn and (Guide.t and Guide.t.Name or "sem alvo") or "desligado"
local cw = Z.WHY.combate
local hp = ""
pcall(function() local h2 = hum(); if h2 then hp = string.format("❤ %.0f/%.0f", h2.Health, h2.MaxHealth) end end)
local pos = ""
pcall(function() local r2 = root(); if r2 then pos = string.format("📍 %d,%d,%d", r2.Position.X, r2.Position.Y, r2.Position.Z) end end)
card.Text = string.format("🖥️ FPS %.0f │ ⚡ %d on │ %s\n🎯 %s │ 👁️ %s │ %s\n⚔️ %s", Core.fps or 0, n, hp, aim, eyes or "-", pos,
cw and (os.clock() - cw.at < 8) and cw.txt or "-")
end)
local stop = addButton(pg, "🛑 PARAR TUDO (desliga tudo na hora)", panic)
stop.BackgroundColor3 = Color3.fromRGB(70, 18, 22); stop.TextColor3 = Color3.fromRGB(255, 190, 190); stop.TextSize = 14; stop.Font = Enum.Font.GothamBold
local whyBox = mk("TextLabel", { Size = UDim2.new(1, -6, 0, 120), BackgroundColor3 = T.item, BorderSizePixel = 0, TextWrapped = true, Visible = false,
TextXAlignment = Enum.TextXAlignment.Left, TextYAlignment = Enum.TextYAlignment.Top, TextColor3 = T.muted, Font = Enum.Font.Gotham, TextSize = 11, Text = "" }, pg)
round(whyBox, 8)
addButton(pg, "❓ Por que nada acontece? (diagnostico rapido)", function()
local t = Z.whyText()
whyBox.Text = t; whyBox.Visible = true
-- why log removed
pcall(function() if setclipboard then setclipboard(t) end end)
end)
addSwitch(pg, "Mostrar opcoes avancadas (sliders, campos, Jobs, Debug)", function() return CFG.Advanced == true end, function(v) Z.setAdvanced(v) end)
addHeader(pg, "Perfis (1 clique)")
local function profile(name, ids)
addButton(pg, name, function()
for _, f in ipairs(features) do if f.on and f.id ~= "antiafk" then setFeature(f, false) end end
for _, id in ipairs(ids) do if byId[id] then setFeature(byId[id], true) end end
pcall(refreshUI); note("perfil: " .. name)
end)
end
profile("👁️ Observador (ESP tudo)", { "esp", "esp_eyes", "esp_item", "esp_npc", "fullbright" })
profile("💎 Cacador de olhos (pega + ESP + aviso)", { "esp_eyes", "eyes", "eyewatch", "fullbright" })
profile("⚔️ Combate full (kill + ESP + jutsu + fuga)", { "kill", "esp", "autojutsu", "retreat", "vacuum" })
profile("👹 Boss hunter (boss + ESP + hover)", { "boss", "esp_npc", "bosswatch", "vacuum", "fullbright" })
-- ativa hover no perfil boss
do local origBoss = nil
for _, ch in ipairs(pg:GetChildren()) do
if ch:IsA("TextButton") and ch.Text and string.find(ch.Text, "Boss hunter") then
local origCb = nil
for _, c2 in ipairs(getconnections(ch.MouseButton1Click)) do origCb = c2; break end
ch.MouseButton1Click:Connect(function() CFG.BossHover = true end)
break
end
end
end
profile("🌾 Farm completo (wood + stone + bone)", { "vacuum", "esp_item", "fullbright" })
profile("🛡️ AFK seguro (stealth + antifall + retreat)", { "stealth", "antifall", "retreat", "fullbright" })
addHeader(pg, "Mais usados")
feat("kill", "⚔️ Auto kill")
feat("esp_eyes", "👁️ ESP olhos")
feat("esp", "👥 ESP jogadores")
feat("eyes", "💎 Auto pegar olhos caidos")
feat("fly", "🕊️ Voar")
quick("Aimbot (mira no jogador da aba Guiado)", function() return CFG.AimOn end, function(v)
CFG.AimOn = v
if v then
if not Guide.on then Guide.aimStarted = true; setFeature(byId.guide, true) end
Guide.tAt = 0
elseif Guide.aimStarted then Guide.aimStarted = false; setFeature(byId.guide, false) end
end)
addHeader(pg, "Atalhos")
addButton(pg, "Resumo dos olhos no mapa", function()
local e = Core.eyeSum
if not e then note("ligue o ESP olhos primeiro"); return end
local names = { rin = "Rinnegan", mke = "Mang. Eterno", mk = "Mangekyo", byak = "Byakugan", sh = "Sharingan", madara = "Madara" }
local parts = {}
for k, n in pairs(e.counts) do parts[#parts + 1] = (names[k] or k) .. " x" .. n end
table.sort(parts)
note(Z.eyeText(e, parts))
end)
addButton(pg, "O que esta ligado agora?", function()
local on = {}
for _, f in ipairs(features) do if f.on then on[#on + 1] = f.label end end
note(#on == 0 and "nada ligado" or (#on .. " ligado(s): " .. table.concat(on, ", ")))
end)
addButton(pg, "Ir ao ponto seguro", function()
if CFG.SafePoint then tpTo(CFG.SafePoint) else note("defina o ponto seguro na aba Teleport") end
end)
addHeader(pg, "Atalhos de teclado")
mk("TextLabel", { Size = UDim2.new(1, -6, 0, 100), BackgroundColor3 = T.item, BorderSizePixel = 0, TextWrapped = true,
TextXAlignment = Enum.TextXAlignment.Left, TextYAlignment = Enum.TextYAlignment.Top, TextColor3 = T.muted,
Font = Enum.Font.Gotham, TextSize = 12,
Text = "  F1 = Abrir/fechar menu\n  F2 = PARAR TUDO\n  F3 = Ligar/desligar auto kill\n  F4 = Ligar/desligar voar\n  F5 = Ligar/desligar ESP\n  F6 = Ligar/desligar auto boss\n  F7 = TP ponto seguro\n  F8 = Ligar/desligar noclip" }, pg)
end
-- Hotkeys globais
pcall(function()
local hotkeys = {
[Enum.KeyCode.F1] = function() setOpen(not gui.Enabled) end,
[Enum.KeyCode.F2] = panic,
[Enum.KeyCode.F3] = function() if byId.kill then setFeature(byId.kill, not byId.kill.on); note("Auto kill: " .. (byId.kill.on and "ON" or "OFF")) end end,
[Enum.KeyCode.F4] = function() if byId.fly then setFeature(byId.fly, not byId.fly.on); note("Fly: " .. (byId.fly.on and "ON" or "OFF")) end end,
[Enum.KeyCode.F5] = function() if byId.esp then setFeature(byId.esp, not byId.esp.on); note("ESP: " .. (byId.esp.on and "ON" or "OFF")) end end,
[Enum.KeyCode.F6] = function() if byId.boss then setFeature(byId.boss, not byId.boss.on); note("Boss: " .. (byId.boss.on and "ON" or "OFF")) end end,
[Enum.KeyCode.F7] = function() if CFG.SafePoint then pcall(tpTo, CFG.SafePoint) else note("defina ponto seguro") end end,
[Enum.KeyCode.F8] = function() if byId.noclip then setFeature(byId.noclip, not byId.noclip.on); note("Noclip: " .. (byId.noclip.on and "ON" or "OFF")) end end,
}
conns[#conns + 1] = UIS.InputBegan:Connect(function(inp, gpe)
if gpe then return end
local fn = hotkeys[inp.KeyCode]
if fn then pcall(fn) end
end)
end)
addButton(pages.Debug, "Descarregar tudo (salva a config)", Z.unload)
Z.headBtn("X", -34, T.bad, Z.unload)
Z.headBtn("\226\150\160", -94, Color3.fromRGB(190, 30, 30), panic)
Z.headBtn("-", -64, T.off, function() setOpen(false) end)
Z.advPages = {}
for _, n in ipairs({ "Combate", "Guiado", "Farm", "Mover", "Seguro", "Visual", "Legado", "Bosses" }) do if pages[n] then Z.advPages[pages[n]] = true end end
function Z.setAdvanced(on)
CFG.Advanced = on
for pgf in pairs(Z.advPages) do
for _, ch in ipairs(pgf:GetChildren()) do if ch.Name == "ADV" then ch.Visible = on end end
end
for _, n in ipairs({ "Jobs", "Debug" }) do if tabBtns[n] then tabBtns[n].Visible = on end end
if not on and (curTab == "Jobs" or curTab == "Debug") then Z.setTab("Inicio") end
Z.applySearch()
end
pcall(Z.setAdvanced, CFG.Advanced == true)
pcall(Z.setTab, "Inicio")
pcall(refreshUI)
pcall(Z.setTheme, CFG.Theme)
pcall(function()
local cam = Workspace.CurrentCamera
local vp = (cam and cam.ViewportSize) or Vector2.new(1280, 720)
local fw, fh = math.min(450, vp.X - 24), math.min(520, vp.Y - 36)
local small = vp.Y < 600
main.Size = UDim2.fromOffset(fw, fh)
main.Position = UDim2.fromOffset(small and 8 or 30, small and 6 or 70)
end)
note("Pronto. Nada liga sozinho. Botao vermelho X = PARAR TUDO.")
end, function(e) return (debug and debug.traceback) and debug.traceback(tostring(e), 2) or tostring(e) end)
if __doomOk then
pcall(function() doomSplashFrame:FindFirstChildOfClass("TextBox").Text = "✅ DOOM V2 pronto!" end)
task.delay(2.5, function() pcall(function() doomSplash:Destroy() end) end)
else
local msg = "DOOM V2 ERRO (me mande este texto):\n" .. tostring(__doomErr)
-- startup log removed
pcall(function() if setclipboard then setclipboard(msg) end end)
pcall(function()
local f, t = doomLabel(doomSplash, msg .. "\n\n(copiado p/ a area de transferencia se o executor deixar)", Color3.fromRGB(240, 80, 80), 40, 260)
doomSplashFrame:Destroy()
local close = Instance.new("TextButton")
close.Size = UDim2.fromOffset(60, 22); close.Position = UDim2.new(1, -66, 0, 4); close.Text = "fechar"; close.TextSize = 12
close.BackgroundColor3 = Color3.fromRGB(60, 20, 20); close.TextColor3 = Color3.new(1, 1, 1); close.Parent = f
close.MouseButton1Click:Connect(function() doomSplash:Destroy() end)
end)
end
