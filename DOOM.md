--[[
  DOOM V2 (Ninja Civilization)  -  Luau, executor side.
  NAO compilado / NAO testado no jogo (escrito sem acesso ao jogo).
  Tudo que depende de dados do jogo (remotes, nomes, onde fica idade/familia)
  esta em CFG. Valor nil = DESCONHECIDO; a funcao que depende dele fica travada.
  Padroes de texto em CFG.* marcados "heuristica" sao palpites de busca por nome
  (substring, sem diferenciar maiuscula); o painel mostra quantos alvos casaram.
  Fluxo recomendado: 1) botao "Dump" 2) botao "Remote log" e faca a acao na mao
  3) preencha CFG com o que apareceu.
]]

-- ===== carregamento seguro (Delta/celular): tela "carregando" + mostra qualquer erro em vez de falhar calado =====
local function doomGui(name)
	local g = Instance.new("ScreenGui")
	g.Name = name; g.ResetOnSpawn = false; g.DisplayOrder = 10000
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
local doomSplash = doomGui("DOOMV2_LOAD")
local doomSplashFrame = doomLabel(doomSplash, "DOOM V2 carregando...", Color3.fromRGB(0, 230, 100), 6, 30)

local __doomOk, __doomErr = xpcall(function()
local Players   = game:GetService("Players")
local RS        = game:GetService("RunService")
local UIS       = game:GetService("UserInputService")
local Workspace = game:GetService("Workspace")
local CoreGui   = game:GetService("CoreGui")
local LP        = Players.LocalPlayer

------------------------------------------------------------------ CONFIG
local CFG = {
	-- combate
	Range          = 80,          -- studs, raio do auto kill
	PvpRange       = 400,         -- studs, raio de busca de players no auto pvp
	NearDist       = 3,           -- studs atras do alvo
	UseNPCs        = true,        -- auto kill tambem mira Humanoids que nao sao players
	WeaponPattern  = nil,         -- {"katana"} etc; nil = primeira Tool
	AttackRemote   = nil,         -- UNKNOWN: RemoteEvent de ataque (achar com Remote log)
	AttackArgs     = nil,         -- UNKNOWN: function(targetModel) return ... end
	-- voo
	FlySpeed       = 80,
	-- idade
	AgeAttribute   = nil,         -- UNKNOWN: nome do atributo no Player/Character
	AgeResolver    = nil,         -- UNKNOWN: function(player) return valor end
	-- vilas
	Villages       = nil,         -- opcional: { {name="X", cf=CFrame.new(...)} }
	VillagePatterns= {"village","vila"},                    -- heuristica
	-- recursos (heuristica, casa contra nome dos pais do prompt + ObjectText/ActionText)
	Resources = {
		wood  = {"wood","tree","log"},
		stone = {"small stone","stone","rock"},
		bone  = {"bone"},
		rope  = {"rope"},
		cloth = {"cloth","fabric"},
	},
	-- loot pvp (heuristica). "ou superior" exige lista de tiers do jogo: UNKNOWN
	PvpLoot        = {"iron","kunai","katana"},
	ArmorHigher    = {},          -- UNKNOWN: nomes dos tiers acima de iron, ex.: {"steel",...}
	-- bosses (heuristica). boss = nome do NPC, drop = nome do item
	BossTargets = {
		samehada = { on=true, boss={"kisame","samehada"}, drop={"samehada"} },
		madara   = { on=true, boss={"madara"},            drop={"madara"}   },
		zabuza   = { on=true, boss={"zabuza"},            drop={"zabuza","kubikiri"} },
	},
	-- olhos
	EyePatterns    = {"rinnegan","rinegan","sharingan","sharingam","mangekyo","mangekyou","manguekiou","byakugan","byakugam","kaleidoscope","caleidoscopio"},   -- heuristica
	MinTomoe       = 2,           -- sharingan precisa ter "N tomoe" no nome >= isto
	EyesFromMadara = true,        -- tambem ataca o boss madara procurando rinnegan
	EyeLevelStep   = nil,         -- UNKNOWN: function() ... end (como upar sharingan)
	-- genes
	GeneReader     = nil,         -- UNKNOWN: function() return "nome da familia" end
	WantedGenes    = {},          -- ex.: {"otsutsuki","rinnegan","8 portoes"}
	RerollAction   = nil,         -- UNKNOWN: function() end; nil = morre (Health=0 e metodos alternativos) e renasce
	SpawnVillage   = "",          -- vila p/ nascer: vazio = 1a carta | 1..4 | "?" aleatoria | parte do nome da vila
	GeneRare       = {"rinnegan","otsutsuki","otutsuki","8 portoes","oito portoes","portoes","8 gates","eight gates","gates","hachimon"},
	GeneStopRare   = true,        -- raro (Rinnegan / Otsutsuki / 8 Portoes): avisa na tela e PARA de resetar
	GeneOpenKey    = "V",         -- TESTAR: tecla que abre o painel "Eu" (icone da pessoa) p/ ler o gene
	GeneSettle     = 2.5,         -- s depois de nascer antes de ler
	GeneKillWait   = 25,
	GeneMax        = 1000,
	RespawnWait    = 1.5,
	-- movimento / cura
	WalkSpeed      = 40,
	JumpPower      = 70,
	-- novos
	AttackInterval = 0.12,        -- s entre ataques
	TargetStuck    = 4,           -- s sem tirar vida do alvo = ignora ele por 20s
	CombatCooldown = 35,          -- informado: a cura so ocorre fora de combate; combate acaba em 35 s
	RetreatResume  = 0.9,         -- volta a lutar quando a vida chegar nisso
	RestMax        = 90,          -- limite de espera (s) caso a vida nao suba
	RetreatBelow   = 0.25,        -- foge para o ponto seguro abaixo de 25% de vida
	SafePoint      = nil,         -- CFrame; definido pelo botao na aba Teleport
	ESPMaxDist     = 1500,        -- studs
	VacuumRadius   = 40,          -- studs para coletar itens sem teleportar
	StealthRadius  = 120,         -- studs: player a menos disso pausa os autos
	StealthResume  = 5,           -- s sem ninguem por perto para retomar
	StealthFlee    = false,       -- true = tambem vai ao ponto seguro quando alguem chega
	HideKey        = nil,         -- UNKNOWN: tecla de uma habilidade de invisibilidade do jogo (opcional)
	EyeBagPattern  = {"eye bag", "eyebag", "bolsa"},   -- heuristica: nome da bolsa de olhos
	EyeBagCraft    = nil,         -- UNKNOWN: function() ... end que fabrica a bolsa (ou use o botao Gravar craft)
	EyeOf          = nil,         -- UNKNOWN: function(player) return "nome do olho" ou nil end
	FuzzyMin       = 0.78,
	HuntEyes       = false,        -- caca automatica de player com Rinnegan/Mangekyo (aviso e sempre)
	UndergroundAttack = true,     -- ataca de baixo da terra: sobe no alvo so p/ golpear/usar jutsu e desce
	AttackDepth    = 45,          -- studs abaixo do alvo enquanto escondido
	SurfaceTime    = 0.10,        -- s que fica em cima do alvo a cada golpe
	GuideScript    = true,        -- teleguiado quando o SCRIPT ataca
	GuideManual    = true,        -- teleguiado quando EU uso jutsu/golpe (teclas e clique)
	GuideMouse     = true,        -- Mouse.Hit/Target apontam p/ o alvo durante o ataque
	GuideArgs      = true,        -- remotes de ataque recebem posicao/direcao/alvo do alvo
	GuideCamera    = true,        -- camera segue o alvo durante o ataque
	GuidePick      = "aim",       -- "aim" = mais perto da mira; "near" = mais perto de mim
	GuideRange     = 300,
	EyeEspDist     = 0,           -- ESP olhos: distancia maxima (0 = sem limite)
	EyeEspHL       = true,        -- contorno brilhante nos olhos raros
	EyeEspAlert    = true,        -- aviso (toast) quando um olho raro aparece
	EyeKinds       = { rin = true, byak = true, mk = true, mke = true, sh = true, madara = true },   -- quais tipos o ESP mostra
	AimOn          = false,       -- aimbot: todos os ataques guiados/mirados no alvo escolhido (nunca liga sozinho)
	AimName        = "",          -- nome (ou parte) do jogador; vazio = jogador mais perto
	GuideLead      = 0.10,        -- s de antecipacao do movimento do alvo
	AimCamera      = true,        -- vira a camera p/ o alvo ao atacar (jutsus/click precisam de mira)
	AutoRelax      = true,        -- se nada casa no rigor atual, aceita nomes um pouco menos parecidos
	JutsuSpam      = true,        -- na caca: spamma jutsus 1-4 alem do soco (o dano do soco e do servidor)
	ChakraReader   = nil,         -- function() return atual, maximo end (auto-detectado quando acha 'chakra')
	ChakraLow      = 0.12,        -- abaixo disso para de gastar e recarrega
	ChakraResume   = 0.6,         -- volta a usar jutsu quando chegar nisso
	ChargeKey      = "C",         -- informado: C (segurado) recarrega chakra; vazio = so espera regenerar
	ChargeFn       = nil,         -- UNKNOWN: alternativa em funcao
	TestStatus     = {},          -- checklist da aba Testes (ok/fail por item)
	Learned        = {},          -- {{termo, nome real}} aprendidos do jogo (persistente)        -- 0.5 a 0.95: quao parecido o nome precisa ser (1 = igual)
	Aliases        = {},          -- grupos extras de sinonimos, ex.: { {"kunai","faca ninja"} }
	Goals          = {},          -- itens que voce quer ter (ex.: {"rinnegan","samehada"}); a espera comeca quando tudo estiver na mochila
	GoalCheck      = nil,         -- opcional: function() return true quando as metas estao cumpridas
	TargetAge      = 100,         -- idade (anos) em que o personagem deve ser salvo
	HideDepth      = 60,          -- studs abaixo do chao para esperar
	SaveCharacter  = nil,         -- UNKNOWN: function() ... end que salva o personagem (ou use o botao Gravar acao de salvar)
	AutoSaveAuthorized = false,   -- so vale na sessao atual; o dono precisa ligar
	StealthMode    = "dive",      -- "dive" (pausa e some embaixo da terra: unico jeito que os outros veem) ou "pause"
	JobNames       = {},          -- nomes dos trabalhos do jogo (a casa e inteligente: EN/PT)
	JobActs        = {},          -- trocas gravadas {nome={path,args,idx}} (persistente)
	JobFor         = {},          -- {funcao="Trabalho"} (ex.: farm_wood="Lenhador"); vazio = adivinha
	AutoJob        = true,        -- troca de trabalho sozinho antes de cada funcao
	JobReader      = nil,         -- function() return nome do trabalho atual end (auto-detectado)
	Theme          = "Doom",      -- Doom, Neon, Toxico, Esmeralda, Sangue
	UIScale        = 1,           -- escala do painel (0.6 a 1.4)
	JutsuKeys      = {"1", "2", "3", "4"},   -- informado: jutsus nas teclas 1 a 4
	ModeKey        = "E",         -- informado: E ativa os modos de TODOS os olhos (sharingan, byakugan, rinnegan, susanoo)
	ModeEvery      = 0,           -- s p/ reapertar E quando o rotulo do modo nao e achado (0 = so 1x por vida)
	EyeCycle       = 8,           -- upar olho: segundos com o modo ligado antes de desligar e ligar de novo (TESTAR)
	UseMode        = true,        -- aperta E uma vez ao comecar cada luta
	JutsuInterval  = 1.5,
	MacroInterval  = 1,           -- s entre repeticoes da acao gravada
	BeastPatterns  = {},          -- bestas: nao usadas (pedido do dono)
	SmoothTP       = false,       -- true = anda por tween em vez de teleporte seco
	TPSpeed        = 120,         -- studs/s do tween
	TargetMode     = "smart",     -- "smart" (pontuacao), "near" (mais perto) ou "lowhp" (menos vida)
	Ignore         = {},          -- {["NomeDoPlayer"]=true} nunca atacar
	SkipTeam       = false,       -- nao atacar quem esta no seu Team
	SafeFlySpeed   = 14,          -- voo lento da aba Seguro (studs/s)
	GeneMethod     = 0,           -- 0 = auto (comeca pela queda no void, que o servidor enxerga); 1 vida 0 | 2 estado Dead | 3 BreakJoints | 4 void
	EspMinTomoe    = 3,           -- ESP de olhos: Sharingan com menos tomoes que isso nao aparece
	EyeNear        = 150,         -- studs: olhos dentro desse raio vem primeiro; se nao houver, vai nos mais longes
	EyePick        = "key",       -- "key" = segura a tecla do botao (E) | "fire" = dispara o botao | "wait" = fica parado e espera voce pegar
	ErrStop        = 12,          -- erros seguidos de uma funcao ate ela ser desligada sozinha (registro em Debug)
	FarmCooldown   = 1.5,         -- s ate repetir o mesmo no de recurso
	Hotkeys        = { fly = "F", noclip = "N", kill = "K", god = "G", esp = "V" },
}

------------------------------------------------------------------ UTIL
local noteAt = {}
local statusLabel, toastFn
local function note(s)
	print("[NC] " .. s)
	if statusLabel then statusLabel.Text = s end
	if toastFn then toastFn(s) end
end

local function root(c) c = c or LP.Character; return c and c:FindFirstChild("HumanoidRootPart") end
local function hum(c) c = c or LP.Character; return c and c:FindFirstChildOfClass("Humanoid") end
local function alive(c) local h = hum(c); return h ~= nil and h.Health > 0 end

local TweenService = game:GetService("TweenService")
CFG.tpS = { n = 0, skip = 0 }   -- contagem de teleportes feitos / evitados (aparece em Desempenho)
local function tpTo(cf)
	local r = root(); if not r then return end
	local st, now = CFG.tpS, os.clock()
	-- so teleporta quando precisa: ja esta no lugar, ou acabou de ir para esse mesmo ponto
	if (cf.Position - r.Position).Magnitude < 5 or (st.pos and now - st.at < 1.5 and (st.pos - cf.Position).Magnitude < 3) then
		st.skip += 1; return false
	end
	st.n += 1; st.pos, st.at = cf.Position, now
	if CFG.SmoothTP then
		local d = (cf.Position - r.Position).Magnitude
		local tw = TweenService:Create(r, TweenInfo.new(math.max(d / CFG.TPSpeed, 0.05), Enum.EasingStyle.Linear), { CFrame = cf })
		tw:Play(); tw.Completed:Wait()
	else
		r.CFrame = cf
	end
	return true
end

-- Comparacao inteligente de nomes: sem acento/maiuscula/CamelCase, sinonimos, erros de digitacao e palavras parecidas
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
	if math.min(#a, #b) <= 4 then return 0 end   -- palavras curtas: so igual ou plural (evita log/dialog, rope/robe)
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
	for i = 1, #out do   -- jogo em ingles ou portugues: traduz palavra a palavra e ignora de/of/the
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
function isBetter(score, dist, bs, bd)   -- maior pontuacao primeiro (faixas de 0.1), depois o mais perto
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
	if d:IsA("ProximityPrompt") then
		if fireproximityprompt then fireproximityprompt(d) else note("executor sem fireproximityprompt") end
	elseif d:IsA("ClickDetector") then
		if fireclickdetector then fireclickdetector(d) else note("executor sem fireclickdetector") end
	end
end

local ncache, nat = {}, 0
local skipUntil = setmetatable({}, { __mode = "k" })
local track = setmetatable({}, { __mode = "k" })
local lastAtk = 0
local function enemiesRaw(playersOnly)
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
	for _, m in ipairs(enemiesRaw(playersOnly)) do
		if (skipUntil[m] or 0) < now then out[#out + 1] = m end
	end
	return out
end

local function trackHit(target)
	local h, now = hum(target), os.clock()
	if not h then return end
	local e = track[target]
	if not e then track[target] = { hp = h.Health, t = now }; return end
	if h.Health < e.hp then e.hp = h.Health; e.t = now
	elseif h.Health > e.hp then e.hp = h.Health end
	if now - e.t > CFG.TargetStuck then
		skipUntil[target] = now + 20; track[target] = nil
		note("alvo sem dano, ignorando " .. target.Name .. " por 20s")
	end
end

local function nearest(list, range, filter)
	local r = root(); if not r then return nil end
	local best, bd
	for _, m in ipairs(list) do
		if not filter or filter(m) then
			local d = (root(m).Position - r.Position).Magnitude
			if d <= range and (not bd or d < bd) then best, bd = m, d end
		end
	end
	return best
end

-- escolha inteligente de alvo: pontua distancia, vida, grupo em volta, valor do olho e mantem o alvo atual (sem trocar toda hora)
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
local function pickTarget(list, range, filter)
	if CFG.TargetMode == "smart" then return Smart.pick(list, range, filter) end
	if CFG.TargetMode ~= "lowhp" then return nearest(list, range, filter) end
	local r = root(); if not r then return nil end
	local best, bh
	for _, m in ipairs(list) do
		if not filter or filter(m) then
			local d = (root(m).Position - r.Position).Magnitude
			local h = hum(m)
			if d <= range and h and (not bh or h.Health < bh) then best, bh = m, h.Health end
		end
	end
	return best
end

local function equip()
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

local autoLearnAttack
local UG = {}
local Guide = { winScript = 0, winManual = 0, scriptUntil = 0, tAt = 0 }
local function clickM1()
	local ok = pcall(function()
		local vim = game:GetService("VirtualInputManager")
		local vs = (Workspace.CurrentCamera or {}).ViewportSize or Vector2.new(800, 600)
		local x, y = vs.X / 2, vs.Y / 2
		vim:SendMouseButtonEvent(x, y, 0, true, game, 1); task.wait(0.03); vim:SendMouseButtonEvent(x, y, 0, false, game, 1)
	end)
	return ok
end
-- controle central: registro de erros/historico, desempenho e trava de combate (um alvo por vez)
local Core = { errs = {}, hist = {}, perf = {}, fps = 60, t0 = os.clock(), lock = {} }
function Core.ring(t, v, max) t[#t + 1] = v; if #t > max then table.remove(t, 1) end end
function Core.event(txt) Core.ring(Core.hist, string.format("[%7.1fs] %s", os.clock() - Core.t0, txt), 300) end
local function attack(target)
	local r, tr = root(), root(target)
	if not (r and tr) then return end
	local now = os.clock()
	local lk = Core.lock   -- varias funcoes de combate ligadas nao podem puxar o personagem para alvos diferentes no mesmo instante
	if lk.t and lk.t ~= target and now < lk.untilT and lk.t.Parent and alive(lk.t) and root(lk.t) then
		Core.blocked = (Core.blocked or 0) + 1
		return
	end
	lk.t, lk.untilT = target, now + 0.8
	Guide.winScript = now + 0.7; Guide.force = target; Guide.scriptUntil = now + 0.25
	local ready = now - lastAtk >= CFG.AttackInterval
	local ug = CFG.UndergroundAttack and UG.surface ~= nil
	if ug then
		if not ready then
			if CFG.AttackInterval - (now - lastAtk) >= 0.7 then UG.hide(tr) end   -- espera curta: fica onde esta; so some se a espera for longa
			return
		end
		UG.surface(tr)
	else
		local pos = tr.Position - tr.CFrame.LookVector * CFG.NearDist
		if (r.Position - tr.Position).Magnitude > CFG.NearDist + 5 then
			r.CFrame = CFrame.lookAt(pos, tr.Position)   -- longe: aproxima uma vez
		else
			r.CFrame = CFrame.lookAt(r.Position, Vector3.new(tr.Position.X, r.Position.Y, tr.Position.Z))   -- perto: so vira, nao teleporta
		end
		if not ready then return end
	end
	lastAtk = now; trackHit(target)
	if CFG.AimCamera then
		local cam = Workspace.CurrentCamera
		if cam then pcall(function() cam.CFrame = CFrame.lookAt(cam.CFrame.Position, tr.Position) end) end
	end
	if CFG.AttackRemote and CFG.AttackArgs then
		pcall(function() CFG.AttackRemote:FireServer(CFG.AttackArgs(target)) end)
	else
		if autoLearnAttack then autoLearnAttack(target) end
		local t = equip()
		if t then t:Activate() end
		clickM1()   -- soco (sem Tool) ou clique primario; o remote correto e aprendido sozinho na hora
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

-- item/no que nao rende (some e volta, nao pega, prompt exige algo que falta): apos N tentativas seguidas
-- pula por um tempo que dobra a cada reincidencia (ate 5 min) e segue para o proximo
local stuck = setmetatable({}, { __mode = "k" })
local function stuckSkip(i) local f = stuck[i]; return f ~= nil and (f.skip or 0) > os.clock() end
local function stuckHit(i, tries, secs, what)
	local now = os.clock()
	local f = stuck[i] or { n = 0, t = now, lvl = 0 }; stuck[i] = f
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
local function nearestLoot(pats, accept)
	local r = root(); if not r then return nil end
	local lo = CFG.AutoRelax and math.max(0.62, CFG.FuzzyMin - 0.14) or CFG.FuzzyMin
	local best, bs, bd
	for _, d in ipairs(toolDrops()) do
		if d.Parent and not stuckSkip(d) and not d.Parent:FindFirstChildOfClass("Humanoid") and (not accept or accept(d.Name)) then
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
		if e.inst.Parent and not stuckSkip(e.inst) and (not accept or accept(e.label)) then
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

local function partFor(inst)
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

local function pickup(inst)
	local r = root(); if not r then return end
	if inst:IsA("Tool") then
		local h = inst:FindFirstChild("Handle") or inst:FindFirstChildWhichIsA("BasePart")
		if not h then return end
		tpTo(h.CFrame + Vector3.new(0, 2, 0))
		if firetouchinterest then
			firetouchinterest(r, h, 0); firetouchinterest(r, h, 1)
		end
		local pr = inst:FindFirstChildWhichIsA("ProximityPrompt", true) or inst:FindFirstChildWhichIsA("ClickDetector", true)
		if pr then task.wait(0.1); act(pr) end
	elseif inst:IsA("BasePart") or inst:IsA("Model") then
		local part = partFor(inst)
		if not part then return end
		tpTo(part.CFrame + Vector3.new(0, 3, 0))
		if firetouchinterest then firetouchinterest(r, part, 0); firetouchinterest(r, part, 1) end
		local pr = inst:FindFirstChildWhichIsA("ProximityPrompt", true) or inst:FindFirstChildWhichIsA("ClickDetector", true)
		if pr then task.wait(0.1); act(pr) end
	else
		local cf = posOf(inst)
		if not cf then return end
		tpTo(cf + Vector3.new(0, 3, 0))
		task.wait(0.15)
		act(inst)
	end
end

local agecache = setmetatable({}, { __mode = "k" })
local function ageOf(p)
	if CFG.AgeResolver then
		local ok, v = pcall(CFG.AgeResolver, p)
		if ok and v ~= nil then return tostring(v) end
	elseif CFG.AgeAttribute then
		local v = p:GetAttribute(CFG.AgeAttribute)
		if v == nil and p.Character then v = p.Character:GetAttribute(CFG.AgeAttribute) end
		if v ~= nil then return tostring(v) end
	end
	local c = p.Character
	if c then
		local hit = agecache[p]
		if hit and os.clock() - hit[1] < 3 then return hit[2] end
		local found = "?"
		local n = 0
		for _, d in ipairs(c:GetDescendants()) do
			n += 1; if n > 300 then break end
			if d:IsA("TextLabel") and d.Text ~= "" and #d.Text < 80 then
				local t = string.lower(d.Text)
				local v = string.match(t, "(%d+)%s*anos") or string.match(t, "(%d+)%s*years") or string.match(t, "(%d+)%s*yrs")
					or string.match(t, "age%s*[:%-]?%s*(%d+)") or string.match(t, "idade%s*[:%-]?%s*(%d+)")
				if v then found = v; break end
			end
		end
		agecache[p] = { os.clock(), found }
		return found
	end
	return "?"
end

-- prioridade: 1 rinnegan, 2 mangekyo eterno, 3 mangekyo, 4 sharingan 3 tomoe, 5 sharingan 2 tomoe, 6 1 tomoe
local KW = {
	rin = { "rinnegan", "rinegan", "rinnegam", "rinne", "rine gan", "samsara eye" },
	byak = { "byakugan", "byakugam", "biakugan", "byakuga", "white eye", "olho branco" },
	mk = { "mangekyo", "mangekyou", "manguekiou", "manguekyo", "mangekyu", "magekyo", "kaleidoscope", "caleidoscopio", "kaleidoscopio" },
	et = { "eternal", "eterno", "eterna", "eternity" },
	sh = { "sharingan", "sharingam", "xaringan", "charingan", "sharigan", "sharingans" },
}
local TOMOEN = { one = 1, um = 1, uma = 1, two = 2, dois = 2, duas = 2, three = 3, tres = 3 }
local function eyeStatus(name)
	if Core.has(name, KW.rin) then return true, "", 1 end
	if Core.has(name, KW.mk) then
		if string.find(Core.eyeNorm(name), "etern", 1, true) then return true, "", 2 end
		return true, "", 3
	end
	if Core.has(name, KW.sh) then
		local n = Core.tomoeOf(name)
		if not n then return false, "tomoe ?", nil end   -- sem numero no nome = desconhecido = recusa
		if n < CFG.MinTomoe then return false, n .. " tomoe", nil end
		return true, "", (n >= 3) and 4 or ((n == 2) and 5 or 6)
	end
	return false, "nao reconhecido", nil
end

-- classificacao para o ESP de olhos (nomes em ingles, portugues ou mal traduzidos): kind = rin | byak | mke | mk | sh, tomoe (ou nil)
local EYE_STEMS = { "shar", "xar", "chari", "rinn", "rine", "mang", "magek", "bya", "biak", "kale", "calei", "tomo" }
Core.LEET = { ["0"] = "o", ["1"] = "i", ["3"] = "e", ["4"] = "a", ["5"] = "s" }
function Core.eyeNorm(name)   -- tolera numeros: "R1nnegan", "Sh4ringan", "Sharingan3", "3Tomoe", "Sharingan_Lv3"
	local ln = normName(name)
	for _ = 1, 2 do ln = string.gsub(ln, "(%a)([01345])(%a)", function(a, d, c) return a .. Core.LEET[d] .. c end) end
	ln = string.gsub(ln, "(%a)(%d)", "%1 %2")
	ln = string.gsub(ln, "(%d)(%a)", "%1 %2")
	return ln
end
function Core.has(name, pats)
	return smartScore(name, pats) >= 0.8 or (string.find(name, "%d") ~= nil and smartScore(Core.eyeNorm(name), pats) >= 0.8)
end
function Core.eyeQuick(name)   -- filtro barato antes da comparacao fuzzy (usado ao varrer o Workspace inteiro)
	local l = string.lower(name)
	if string.find(l, "%d") then l = Core.eyeNorm(name) end
	for _, st in ipairs(EYE_STEMS) do if string.find(l, st, 1, true) then return true end end
	return false
end
Core.ROMAN = { i = 1, ii = 2, iii = 3 }
function Core.tomoeOf(name)   -- numero de tomoes, ou nil se o nome nao diz
	local ln = Core.eyeNorm(name)
	local n = tonumber(string.match(ln, "(%d)%s*tomo")) or tonumber(string.match(ln, "tomo%a*%s*[x#]?%s*(%d)%f[%D]"))
	if n then return n end
	local w = string.match(ln, "(%a+)%s+tomo")
	if w and (TOMOEN[w] or Core.ROMAN[w]) then return TOMOEN[w] or Core.ROMAN[w] end
	if string.find(ln, "tomo", 1, true) and (string.find(ln, "tri", 1, true) or string.find(ln, "triple", 1, true)) then return 3 end
	-- numero solto no nome ("Sharingan 3", "Sharingan Lv 3", "Sharingan x3", "Sharingan III"): 1 a 3, ignora IDs grandes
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
	if Core.has(name, KW.rin) then return "rin" end
	if Core.has(name, KW.byak) then return "byak" end
	if Core.has(name, KW.mk) then return string.find(ln, "etern", 1, true) and "mke" or "mk" end
	if Core.has(name, KW.sh) then return "sh", Core.tomoeOf(name) end
	return nil
end
local EYE_LABEL = { rin = "Rinnegan", byak = "Byakugan", mk = "Mangekyo", mke = "Mangekyo Eterno" }
function Core.eyeLabel(kind, n)
	if kind == "sh" then return "Sharingan " .. (n and (n .. " tomoe") or "? tomoe") end
	return EYE_LABEL[kind] or tostring(kind)
end
function Core.eyeShow(kind, n)   -- o ESP mostra tudo, menos Sharingan de 1 e 2 tomoes (CFG.EspMinTomoe)
	if not kind then return false end
	if kind == "sh" and n and n < (CFG.EspMinTomoe or 3) then return false end
	return true
end
local EYE_COLOR = { rin = Color3.fromRGB(190, 110, 255), byak = Color3.fromRGB(200, 230, 255), mk = Color3.fromRGB(255, 90, 90),
	mke = Color3.fromRGB(255, 40, 80), sh = Color3.fromRGB(80, 255, 140), madara = Color3.fromRGB(255, 200, 60) }
function Core.eyeColor(kind, n)
	if kind == "sh" and not n then return Color3.fromRGB(255, 170, 60) end   -- numero de tomoes desconhecido
	return EYE_COLOR[kind] or Color3.fromRGB(255, 255, 255)
end

-- olhos caidos no mapa: Tools, prompts/cliques e Parts/Models cujo nome casa com CFG.EyePatterns
Core.ec, Core.et = {}, 0
local function eyeCandidates()
	if os.clock() - Core.et < 1.5 then return Core.ec end
	Core.et = os.clock()
	local out, seen, seenPart = {}, {}, {}
	local function add(inst, name, isPrompt, need)
		if seen[inst] or #out >= 150 then return end
		local part = partFor(inst)
		if not part or seenPart[part] then return end
		if not isPrompt then   -- item solto: ignora olho equipado em personagem VIVO, em Tool de jogador, decals etc.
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
		local ok, why, rank = eyeStatus(name)
		local kind, tn = Core.eyeKind(name)
		out[#out + 1] = { inst = inst, part = part, name = name, ok = ok, why = why, rank = rank, needBag = need,
			kind = kind, tomoe = tn, show = Core.eyeShow(kind, tn), label = kind and Core.eyeLabel(kind, tn) or name }
	end
	-- 1) prompts (corpo de player morto: "Sharingan - 1 tomoe" / "Precisa de uma bolsa para os olhos"): le o texto do proprio prompt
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
	-- 2) Tools soltas no chao
	for _, d in ipairs(toolDrops()) do
		if d.Parent and (matchAny(d.Name, CFG.EyePatterns) or Core.eyeKind(d.Name)) then add(d, d.Name) end
	end
	-- 3) Parts/Models com o nome do olho (so se nada acima cobriu a mesma peca)
	if os.clock() - (Core.partAt or -99) > 6 then   -- varrer o Workspace inteiro e caro: so a cada 6s
		Core.partAt = os.clock(); Core.partList = {}; Core.madaraList = {}
		for _, d in ipairs(Workspace:GetDescendants()) do
			if d:IsA("Model") and not Players:GetPlayerFromCharacter(d) then
				if string.find(string.lower(d.Name), "madar", 1, true) then
					Core.madaraList[#Core.madaraList + 1] = d
				elseif #Core.madaraList < 60 and d:FindFirstChildOfClass("Humanoid") then
					Core.madaraList[#Core.madaraList + 1] = d   -- boss / NPC / corpo: verificado pelo scanner de olhos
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

local eyeFail = setmetatable({}, { __mode = "k" })   -- olho que nao deu pra pegar: nao fica preso nele
eyeFailSkip = function(i) local f = eyeFail[i]; return f and (f.skip or 0) > os.clock() end
function Core.scanEye(key, objs)   -- melhor olho achado em atributos, valores, ferramentas, prompts e textos de um jogador/boss/corpo
	Core.pek = Core.pek or setmetatable({}, { __mode = "k" })
	local e = Core.pek[key]
	if e and os.clock() - e.t < 3 then return e.kind, e.n end
	local PRI = { rin = 1, mke = 2, mk = 3, byak = 4, sh = 5 }
	local bk, bn
	local function chk(x)
		if type(x) ~= "string" or #x > 100 then return end
		local k, n = Core.eyeKind(x)
		if k and Core.eyeShow(k, n) then
			if not bk or PRI[k] < PRI[bk] or (k == bk and (n or 0) > (bn or 0)) then bk, bn = k, n end
		end
	end
	for _, o in ipairs(objs) do
		if o then
			for k, v in pairs(o:GetAttributes()) do chk(k); chk(v) end
			local n = 0
			for _, d in ipairs(o:GetDescendants()) do
				n += 1; if n > 500 then break end
				if d:IsA("StringValue") then chk(d.Name); chk(d.Value)
				elseif d:IsA("Tool") or d:IsA("Accessory") then chk(d.Name)
				elseif d:IsA("ProximityPrompt") then chk(d.ObjectText); chk(d.ActionText)
				elseif d:IsA("TextLabel") then chk(d.Text)
				elseif d:IsA("BasePart") or d:IsA("Model") then chk(d.Name) end
			end
		end
	end
	Core.pek[key] = { t = os.clock(), kind = bk, n = bn }
	return bk, bn
end
function Core.playerEyeKind(p) return Core.scanEye(p, { p, p.Character }) end
function Core.eyeExtra()   -- entradas do ESP que nao sao itens soltos: jogadores vivos, corpos de jogadores mortos, bosses/NPCs e o Madara
	local out = {}
	for _, p in ipairs(Players:GetPlayers()) do
		local c = p.Character
		if p ~= LP and c then
			local pr = root(c) or c.PrimaryPart or c:FindFirstChildWhichIsA("BasePart")
			if pr then
				local k, n = Core.playerEyeKind(p)
				if k then
					out[#out + 1] = { inst = p, part = pr, kind = k, tomoe = n, show = true, extra = true,
						label = Core.eyeLabel(k, n) .. " (" .. p.Name .. (alive(c) and "" or ", morto") .. ")" }
				end
			end
		end
	end
	for _, m in ipairs(Core.madaraList or {}) do
		local pr = m.Parent and (root(m) or m.PrimaryPart or m:FindFirstChildWhichIsA("BasePart"))
		if pr then
			local isMadara = string.find(string.lower(m.Name), "madar", 1, true) ~= nil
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
local function bestEye()   -- olhos perto (CFG.EyeNear) primeiro; se nao houver nenhum perto, vai nos mais longes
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

------------------------------------------------------------------ FEATURES
local features, byId = {}, {}
function Core.active()
	local out = {}
	for _, f in ipairs(features) do if f.on then out[#out + 1] = f.id end end
	return out
end
function Core.err(id, msg)   -- guarda qual funcao falhou e quais estavam ligadas na hora
	Core.ring(Core.errs, { t = os.clock() - Core.t0, id = id, msg = string.sub(tostring(msg), 1, 240), active = table.concat(Core.active(), ",") }, 120)
end
local setFeature
local huntBusy = false
local retreatBusy = false
local Job = {}
local function def(f) features[#features + 1] = f; byId[f.id] = f; return f end

-- vida infinita (so vale se o servidor confia no cliente; dano via servidor nao e impedido)
local rest = { on = false }
def { id = "retreat", label = "Fugir e esperar curar (sai do combate)", every = 0.3,
	gate = function()
		if not CFG.SafePoint then   -- sem ponto definido: usa o spawn do mapa, ou onde voce esta agora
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
			if (r.Position - CFG.SafePoint.Position).Magnitude > 40 then r.CFrame = CFG.SafePoint end
			local waited, frac = now - rest.t0, h.Health / h.MaxHealth
			if waited >= CFG.CombatCooldown + 1 and (frac >= CFG.RetreatResume or waited >= CFG.RestMax) then
				rest.on = false; retreatBusy = false
				note(string.format("curado (%.0f%%): voltando", frac * 100))
			end
			return
		end
		if h.Health > 0 and h.Health / h.MaxHealth < CFG.RetreatBelow then
			rest = { on = true, t0 = now }; retreatBusy = true
			r.CFrame = CFG.SafePoint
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
		r.CFrame = lastGround + Vector3.new(0, 5, 0); note("anti-queda")
	end
end }

def { id = "vacuum", label = "Coletar itens perto", every = 0.4,
	step = function()
		local r = root(); if not r then return end
		for _, d in ipairs(toolDrops()) do
			if d.Parent and not d.Parent:FindFirstChildOfClass("Humanoid") then
				local h = d:FindFirstChild("Handle") or d:FindFirstChildWhichIsA("BasePart")
				if h and (h.Position - r.Position).Magnitude <= CFG.VacuumRadius then
					if firetouchinterest then firetouchinterest(r, h, 0); firetouchinterest(r, h, 1)
					else   -- sem firetouchinterest: um unico salto ate o item mais perto (sem voltar), um item por passo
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
do
local iesp = {}
local function iespDrop(d)
	local o = iesp[d]
	if o then pcall(function() o.bb:Destroy() end); iesp[d] = nil end
end
function iespClear() for d in pairs(iesp) do iespDrop(d) end end
def { id = "esp_item", label = "ESP itens caidos", every = 1, stop = iespClear, step = function()
	local seen, r, count = {}, root(), 0
	for _, d in ipairs(toolDrops()) do
		if d.Parent and not d.Parent:FindFirstChildOfClass("Humanoid") and count < 80 then
			local h = d:FindFirstChild("Handle") or d:FindFirstChildWhichIsA("BasePart")
			if h then
				count += 1; seen[d] = true
				local o = iesp[d]
				if not o then
					local bb = Instance.new("BillboardGui")
					bb.Size = UDim2.fromOffset(150, 22); bb.AlwaysOnTop = true; bb.Adornee = h; bb.Parent = espHost() or h
					local tl = Instance.new("TextLabel")
					tl.Size = UDim2.fromScale(1, 1); tl.BackgroundTransparency = 1; tl.TextScaled = true
					tl.TextColor3 = Color3.fromRGB(120, 255, 180); tl.TextStrokeTransparency = 0; tl.Parent = bb
					o = { bb = bb, tl = tl }; iesp[d] = o
				end
				o.tl.Text = d.Name .. " " .. (r and math.floor((h.Position - r.Position).Magnitude) or 0) .. "m"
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
Core.RARE = { rin = "[!!!] ", mke = "[!!!] ", mk = "[!!] ", madara = "[!!] ", byak = "[!] ", sh = "[!] " }
def { id = "esp_eyes", label = "ESP olhos (todos, menos Sharingan 1-2 tomoes)", every = 1, stop = eespClear, step = function()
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
	local counts, nearest, nd = {}, nil, math.huge
	for _, c in ipairs(list) do
		local kindOn = c.kind == nil or CFG.EyeKinds[c.kind] ~= false
		local dist = r and (c.part.Position - r.Position).Magnitude or 0
		if c.show and kindOn and c.inst.Parent and c.part.Parent and (CFG.EyeEspDist <= 0 or dist <= CFG.EyeEspDist) then
			seen[c.inst] = true
			counts[c.kind or "?"] = (counts[c.kind or "?"] or 0) + 1
			if dist < nd then nd, nearest = dist, c end
			local rare = c.kind == "rin" or c.kind == "mke" or c.kind == "mk" or c.kind == "madara"
			local col = Core.eyeColor(c.kind, c.tomoe)
			local o = eesp[c.inst]
			if not o then
				local bb = Instance.new("BillboardGui")
				bb.Size = rare and UDim2.fromOffset(260, 32) or UDim2.fromOffset(210, 26)
				bb.AlwaysOnTop = true; bb.StudsOffset = Vector3.new(0, 2, 0)
				bb.Adornee = c.part; bb.Parent = espHost() or c.part
				local tl = Instance.new("TextLabel")
				tl.Size = UDim2.fromScale(1, 1); tl.BackgroundTransparency = 1; tl.TextScaled = true
				tl.Font = Enum.Font.GothamBold; tl.TextStrokeTransparency = 0; tl.Parent = bb
				o = { bb = bb, tl = tl }; eesp[c.inst] = o
				if rare and CFG.EyeEspAlert then note("Olho raro: " .. c.label .. " (" .. math.floor(dist) .. "m)") end
			end
			o.bb.Adornee = c.part
			o.tl.TextColor3 = col
			o.tl.TextTransparency = (not rare and dist > 400) and 0.35 or 0
			-- contorno brilhante so nos raros (liga/desliga em tempo real)
			if rare and CFG.EyeEspHL then
				if not o.hl then
					pcall(function()
						local hl = Instance.new("Highlight")
						hl.FillTransparency = 0.6; hl.OutlineTransparency = 0
						hl.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
						hl.Adornee = c.part; hl.Parent = espHost() or c.part
						o.hl = hl
					end)
				end
				if o.hl then o.hl.FillColor = col; o.hl.OutlineColor = col; o.hl.Adornee = c.part end
			elseif o.hl then pcall(function() o.hl:Destroy() end); o.hl = nil end
			o.tl.Text = (Core.RARE[c.kind] or "") .. c.label .. " " .. math.floor(dist) .. "m"
				.. ((c.needBag and hasBagNow and not hasBagNow()) and " [sem bolsa]" or "")
				.. ((eyeFailSkip and eyeFailSkip(c.inst)) and " [pulado]" or "")
		end
	end
	for i in pairs(eesp) do if not seen[i] then eespDrop(i) end end
	Core.eyeSum = { counts = counts, nearest = nearest and (nearest.label .. " " .. math.floor(nd) .. "m") or nil, at = os.clock() }
end }

end

local DIGITS = { ["0"] = "Zero", ["1"] = "One", ["2"] = "Two", ["3"] = "Three", ["4"] = "Four",
	["5"] = "Five", ["6"] = "Six", ["7"] = "Seven", ["8"] = "Eight", ["9"] = "Nine" }
local function tapKey(name)
	local ok, code = pcall(function() return Enum.KeyCode[DIGITS[name] or string.upper(name)] end)
	if not ok or not code then note("tecla invalida: " .. tostring(name)); return end
	local vim = game:GetService("VirtualInputManager")
	Guide.winScript = os.clock() + 0.7; Guide.scriptUntil = os.clock() + 0.25
	vim:SendKeyEvent(true, code, false, game); task.wait(0.05); vim:SendKeyEvent(false, code, false, game)
end

------------------------------------------------------------------ HUD / TELA DE VILAS / MODO (E)  (formatos vistos no video do jogo)
-- tela "Escolha sua aldeia": 4 cartas (nome da vila, "Kage fulano", "Populacao N", selo SELECIONADO) + botao "Junte-se a <vila>"
-- painel "Eu": cartas Atributo / Forca / Saude / Chakra / Altura / Cla / Rinnegan ("Nenhum" = sem)
-- em cima da cabeca: "vila - Kage" / "Nome Cla - Idade N" / "trabalho - altura"
-- rotulo do modo: "E  Sharingan + Byakugan" (sem tempo = pronto; com "- 59s" = ligado)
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
			if sg.Name ~= "DOOMV2" then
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

-- ---- tela de escolha de vila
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
		local vim = game:GetService("VirtualInputManager")
		local gi = game:GetService("GuiService"):GetGuiInset()
		local p, s = b.AbsolutePosition, b.AbsoluteSize
		local sg = b:FindFirstAncestorOfClass("ScreenGui")
		local dy = (sg and not sg.IgnoreGuiInset) and gi.Y or 0
		local x, y = p.X + s.X / 2, p.Y + s.Y / 2 + dy
		vim:SendMouseMoveEvent(x, y, game); task.wait(0.06)
		vim:SendMouseButtonEvent(x, y, 0, true, game, 1); task.wait(0.07)
		vim:SendMouseButtonEvent(x, y, 0, false, game, 1)
	end)
end

function Spawn.choose(items)   -- CFG.SpawnVillage: vazio = 1a | 1..4 | "?" aleatoria | parte do nome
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

function Spawn.pick(res, forceReal)   -- clica a carta, confirma o SELECIONADO e aperta "Junte-se a ..."
	local it = Spawn.choose(res.items)
	if not it then return false end
	Spawn.click(it.b, forceReal)
	task.wait(0.5)
	local r2 = Spawn.scan() or res
	local picked = false
	for _, x in ipairs(r2.items) do if x.name == it.name and x.sel then picked = true end end
	if not picked then Spawn.click(it.b, true); task.wait(0.5); r2 = Spawn.scan() or r2 end
	local j = r2.join or res.join
	if j and j.Parent then Spawn.click(j, forceReal) end
	return true, it.name
end

local MENU_BTN = { "jogar", "play", "jogar novamente", "play again", "reviver", "respawn", "renascer", "continuar" }
function Spawn.menuBtn()   -- menu inicial / morte: botao "Jogar"
	for _, l in ipairs(allLabels()) do
		if l:IsA("TextButton") and shown(l) then
			local n = normName(l.Text)
			for _, w in ipairs(MENU_BTN) do if n == w then return l end end
		end
	end
	return nil
end

function Spawn.watch()   -- so roda sob demanda (aba Teleport / genes); parado pelo PARAR TUDO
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

-- ---- em cima da cabeca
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

-- ---- painel "Eu"
local EUK = { atributo = "atributo", trait = "atributo", attribute = "atributo", forca = "forca", strength = "forca", saude = "saude",
	health = "saude", chakra = "chakra", altura = "altura", height = "altura", cla = "cla", clan = "cla", rinnegan = "rinnegan" }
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

-- ---- chakra pela barra azul do HUD
function HUD.chakra()   -- fracao 0..1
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

-- ---- rotulo do modo (tecla E)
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

-- ---- tecla E: todos os olhos (todos os sharingan, todos os rinnegan, susanoo) usam a mesma tecla
function Mode.state()   -- "ready" (sem tempo no rotulo) | "busy" (ligado, com contagem) | "unknown" (rotulo nao achado)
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
				if CFG.StealthFlee and CFG.SafePoint and CFG.StealthMode == "pause" then r.CFrame = CFG.SafePoint end
			end
		elseif stealthActive and now - stealthSeen > CFG.StealthResume then
			stealthActive = false; stealthPaused = false; diveUp()
			note("discreto: area livre, voltando")
		end
	end }

local alertHook, doSave, legacyState, eyeAlertHook = nil, nil, function() return "off" end, function() end
local saveAct = {}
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
	local m = string.match(ageOf(LP), "%d+%.?%d*")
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
	local bv = Instance.new("BodyVelocity")
	bv.MaxForce = Vector3.one * 1e9; bv.Velocity = Vector3.zero; bv.Parent = r
	legacy.bv = bv
end
local function startHide()
	local r = root(); if not r then return false end
	legacy.home = r.CFrame
	local g = groundBelow(r.Position)
	legacy.hold = CFrame.new(g.X, g.Y - CFG.HideDepth, g.Z)
	legacy.noclipWasOn = byId.noclip.on
	setFeature(byId.noclip, true)
	r.CFrame = legacy.hold
	holdBV(r)
	return true
end
diveDown = function()
	if legacy.hold or (legacy.state ~= "off" and legacy.state ~= "monitor") then return end
	if startHide() then legacy.diving = true end
end
local function stopHide()
	if legacy.bv then legacy.bv:Destroy(); legacy.bv = nil end
	if not legacy.noclipWasOn then setFeature(byId.noclip, false) end
	local r = root()
	if r and legacy.home then r.CFrame = legacy.home end
	legacy.hold, legacy.home = nil, nil
end
diveUp = function() if legacy.diving then legacy.diving = false; stopHide() end end

def { id = "legacy", label = "Esconder e esperar a idade alvo", every = 1,
	gate = function()
		if not goalsReady() then return "defina as metas na aba Legado" end
		return nil
	end,
	start = function() legacy.state = "monitor"; legacy.alertAt = 0; legacy.ageWarned = false; legacy.autoTried = false end,
	stop = function()
		if legacy.state == "hiding" or legacy.state == "alert" or legacy.state == "done" then stopHide() end
		legacy.state = "off"
		if alertHook then alertHook(nil) end
	end,
	step = function()
		if legacy.state == "monitor" then
			if goalsDone() then
				note("metas concluidas: escondendo embaixo da terra")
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
	end }

end

local lastFight = 0
def { id = "autojutsu", label = "Auto jutsu (1-4) + modo (E)", every = 0.2,
	gate = function()
		if #CFG.JutsuKeys == 0 then return "CFG.JutsuKeys vazio" end
		return nil
	end,
	step = function()
		local tgt = nearest(enemies(false), CFG.Range)
		if not tgt then return end
		local now = os.clock()
		Guide.force = tgt
		if now - lastFight > 10 or Mode.state() == "ready" then if Mode.press() then task.wait(0.3) end end
		lastFight = now
		if now - (noteAt.jutsu or 0) < CFG.JutsuInterval then return end
		noteAt.jutsu = now
		local run = UG.run or function(_, f) f() end
		run(tgt, function()
			for _, k in ipairs(CFG.JutsuKeys) do tapKey(k); task.wait(0.15) end
		end)
	end }

function Core.godBind()
	if Core.godC then Core.godC:Disconnect(); Core.godC = nil end
	local h = hum()
	Core.godH = h
	if h then
		Core.godC = h.HealthChanged:Connect(function(hp)   -- restaura na hora, sem esperar o proximo ciclo
			if hp > 0 and hp < h.MaxHealth then h.Health = h.MaxHealth end
		end)
	end
end
def { id = "god", label = "Vida infinita", every = 0.05,
	start = function() Core.godBind() end,
	stop = function() if Core.godC then Core.godC:Disconnect(); Core.godC = nil end; Core.godH = nil end,
	step = function()
		local h = hum()
		if h and h ~= Core.godH then Core.godBind() end   -- personagem novo
		if h and h.Health > 0 and h.Health < h.MaxHealth then h.Health = h.MaxHealth end
	end }

-- voar
local fly = {}
def { id = "fly", label = "Voar (WASD/Space/Ctrl)",
	start = function()
		local r = root(); if not r then return end
		fly.bv = Instance.new("BodyVelocity"); fly.bv.MaxForce = Vector3.one * 1e9; fly.bv.Parent = r
		fly.bg = Instance.new("BodyGyro"); fly.bg.MaxTorque = Vector3.one * 1e9; fly.bg.P = 1e4; fly.bg.Parent = r
		fly.c = RS.RenderStepped:Connect(function()
			local r2, cam = root(), Workspace.CurrentCamera
			if not (r2 and fly.bv and fly.bv.Parent) then return end
			local d = Vector3.zero
			if UIS:IsKeyDown(Enum.KeyCode.W) then d += cam.CFrame.LookVector end
			if UIS:IsKeyDown(Enum.KeyCode.S) then d -= cam.CFrame.LookVector end
			if UIS:IsKeyDown(Enum.KeyCode.D) then d += cam.CFrame.RightVector end
			if UIS:IsKeyDown(Enum.KeyCode.A) then d -= cam.CFrame.RightVector end
			if UIS:IsKeyDown(Enum.KeyCode.Space) then d += Vector3.yAxis end
			if UIS:IsKeyDown(Enum.KeyCode.LeftControl) then d -= Vector3.yAxis end
			local want = d.Magnitude > 0 and d.Unit * (Core.flySlow and (CFG.SafeFlySpeed or 14) or CFG.FlySpeed) or Vector3.zero
			fly.bv.Velocity = Core.flySlow and fly.bv.Velocity:Lerp(want, 0.12) or want   -- lento: acelera e freia suave
			fly.bg.CFrame = cam.CFrame
		end)
	end,
	stop = function()
		if fly.c then fly.c:Disconnect() end
		if fly.bv then fly.bv:Destroy() end
		if fly.bg then fly.bg:Destroy() end
		fly = {}
		Core.flySlow = false
		-- parou no ar: desce devagar (so no eixo Y) ate tocar o chao, para nao levar dano de queda
		local h, r = hum(), root()
		if h and r and h.FloorMaterial == Enum.Material.Air then
			local bv = Instance.new("BodyVelocity")
			bv.MaxForce = Vector3.new(0, 1e9, 0); bv.Velocity = Vector3.new(0, -12, 0); bv.Parent = r
			task.spawn(function()
				local t0 = os.clock()
				while bv.Parent and os.clock() - t0 < 20 do
					task.wait(0.1)
					local h2 = hum()
					if not h2 or h2.FloorMaterial ~= Enum.Material.Air then break end
				end
				pcall(function() bv:Destroy() end)
			end)
		end
	end }

-- ESP players
local esp = {}
local function espClear()
	for _, o in pairs(esp) do pcall(function() o.hl:Destroy(); o.bb:Destroy() end) end
	esp = {}
end
def { id = "esp", label = "ESP players (+idade)", every = 0.3, stop = espClear, step = function()
	local me = root()
	for p, o in pairs(esp) do
		if not p.Parent or not p.Character or o.char ~= p.Character then
			pcall(function() o.hl:Destroy(); o.bb:Destroy() end); esp[p] = nil
		end
	end
	for _, p in ipairs(Players:GetPlayers()) do
		local c = p.Character
		if p ~= LP and c and root(c) and hum(c)
			and (not me or (root(c).Position - me.Position).Magnitude <= CFG.ESPMaxDist) then
			local o = esp[p]
			if not o then
				local hl = Instance.new("Highlight")
				hl.FillTransparency = 0.7; hl.OutlineColor = Color3.new(1, 0, 0); hl.Adornee = c; hl.Parent = espHost() or c
				local bb = Instance.new("BillboardGui")
				bb.Size = UDim2.fromOffset(180, 36); bb.AlwaysOnTop = true
				bb.StudsOffset = Vector3.new(0, 3.5, 0); bb.Adornee = root(c); bb.Parent = espHost() or root(c)
				local tl = Instance.new("TextLabel")
				tl.Size = UDim2.fromScale(1, 1); tl.BackgroundTransparency = 1
				tl.TextColor3 = Color3.new(1, 1, 1); tl.TextStrokeTransparency = 0
				tl.TextScaled = true; tl.Parent = bb
				o = { hl = hl, bb = bb, tl = tl, char = c }; esp[p] = o
			end
			local h = hum(c)
			local dist = me and math.floor((root(c).Position - me.Position).Magnitude) or 0
			o.tl.Text = string.format("%s [%d/%d] %dm | idade: %s", p.Name,
				math.floor(h.Health), math.floor(h.MaxHealth), dist, ageOf(p))
			o.hl.OutlineColor = Color3.fromHSV(math.clamp(h.Health / h.MaxHealth, 0, 1) * 0.33, 1, 1)
		elseif esp[p] then
			pcall(function() esp[p].hl:Destroy(); esp[p].bb:Destroy() end); esp[p] = nil
		end
	end
end }

-- auto kill
def { id = "kill", label = "Auto kill", every = 0.15, step = function()
	local t = pickTarget(enemies(false), CFG.Range)
	if t then attack(t) end
end }

-- auto farm de recursos
local cool = setmetatable({}, { __mode = "k" })
for _, kind in ipairs({ "wood", "stone", "bone", "rope", "cloth" }) do
	def { id = "farm_" .. kind, label = "Auto farm " .. kind, every = 0.5, step = function()
		local r = root(); if not r then return end
		local best, bs, bd
		for _, e in ipairs(interactables()) do
			if e.inst.Parent and not stuckSkip(e.inst) and os.clock() - (cool[e.inst] or 0) > CFG.FarmCooldown then
				local sc = smartScore(e.label, CFG.Resources[kind])
				if sc >= CFG.FuzzyMin then
					local cf = posOf(e.inst)
					if cf then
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
		tpTo(posOf(best.inst) + Vector3.new(0, 3, 0))
		task.wait(0.15); act(best.inst)
		cool[best.inst] = os.clock()
		stuckHit(best.inst, 8, 30, "farm " .. kind)
	end }
end

-- auto farm pvp (loot por nome; como o loot aparece no jogo e UNKNOWN)
local function pvpAccept()
	local pats = {}
	for _, p in ipairs(CFG.PvpLoot) do pats[#pats + 1] = p end
	for _, p in ipairs(CFG.ArmorHigher) do pats[#pats + 1] = p end
	return pats
end
def { id = "pvp", label = "Auto farm PvP (loot)", every = 0.25, step = function()
	local loot = nearestLoot(pvpAccept())
	if loot then pickup(loot); stuckHit(loot, 5, 60, "loot pvp"); return end
	local t = pickTarget(enemies(true), CFG.PvpRange)
	if t then attack(t) end
end }

-- espadas de boss
def { id = "boss", label = "Auto espadas de boss", every = 0.25, step = function()
	local dropPats, bossPats = {}, {}
	for _, b in pairs(CFG.BossTargets) do
		if b.on then
			for _, x in ipairs(b.drop) do dropPats[#dropPats + 1] = x end
			for _, x in ipairs(b.boss) do bossPats[#bossPats + 1] = x end
		end
	end
	local loot = nearestLoot(dropPats)
	if loot then pickup(loot); stuckHit(loot, 5, 60, "loot boss"); return end
	local t = nearest(enemies(false), 1e5, function(m) return matchAny(m.Name, bossPats) end)
	if t then attack(t) elseif os.clock() - (noteAt.boss or 0) > 10 then
		noteAt.boss = os.clock(); note("boss: nenhum boss casou (ajuste CFG.BossTargets)")
	end
end }

-- olhos
local MADARA = { "madara" }
local bag = {}
local function hasBag()
	for _, c in ipairs({ LP.Backpack, LP.Character }) do
		if c then
			for _, t in ipairs(c:GetChildren()) do
				if t:IsA("Tool") and matchAny(t.Name, CFG.EyeBagPattern) then return true end
			end
		end
	end
	return false
end
hasBagNow = hasBag
local bagTries, bagAt, bagWarned = 0, 0, false
local CRAFT_P = { "craft", "crafting", "fabricar", "bancada", "workbench", "forja", "forge" }
local function ensureBag()   -- true = pode sair pegando olhos
	if hasBag() then bagTries = 0; return true end
	local craft = CFG.EyeBagCraft
	if not craft and bag.r then craft = function() bag.r:FireServer(table.unpack(bag.args, 1, bag.args.n)) end end
	if not craft then   -- sem craft gravado: tenta a bancada/craft mais perto (palpite) algumas vezes
		local station
		if bagTries < 3 and os.clock() - bagAt >= 8 then
			local r, bd = root(), nil
			for _, e in ipairs(interactables()) do
				local cf = r and e.inst.Parent and posOf(e.inst)
				if cf and (smartScore(e.label, CRAFT_P) >= 0.9 or smartScore(e.inst.Parent.Name, CRAFT_P) >= 0.9) then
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

function Core.eyeGo(inst)   -- aproxima UMA vez (so se estiver fora do alcance do botao), depois fica parado e pega
	local part = partFor(inst); local r = root()
	if not (part and r) then return end
	local isPrompt = inst:IsA("ProximityPrompt")
	local reach = isPrompt and inst.MaxActivationDistance or 10
	if (part.Position - r.Position).Magnitude > math.max(reach - 2, 4) then
		tpTo(part.CFrame + Vector3.new(0, 3, 0)); task.wait(0.3)
		r = root(); if not r then return end
	end
	local mode = CFG.EyePick or "key"
	if mode == "wait" then return end   -- parado; o jogador pega
	if isPrompt then
		if (part.Position - r.Position).Magnitude > reach + 2 then return end   -- nao chegou: nao tenta
		if mode == "key" then
			local key = inst.KeyboardKeyCode
			if key == Enum.KeyCode.Unknown then key = Enum.KeyCode.E end
			local vim = game:GetService("VirtualInputManager")
			pcall(function() vim:SendKeyEvent(true, key, false, game) end)
			task.wait(math.max(inst.HoldDuration, 0.1) + 0.25)
			pcall(function() vim:SendKeyEvent(false, key, false, game) end)   -- sempre solta a tecla
		else act(inst) end
	elseif inst:IsA("Tool") then pickup(inst)
	else act(inst) end
end
def { id = "eyes", label = "Auto get olhos (prioridade)", every = 0.3, step = function()
	if not ensureBag() then return end
	local drop, dr, dd = bestEye()
	local pl, pr, pd
	local r = root()
	if CFG.EyeOf and r then
		for _, p in ipairs(Players:GetPlayers()) do
			if p ~= LP and alive(p.Character) and root(p.Character) and not CFG.Ignore[p.Name] then
				local ok, nm = pcall(CFG.EyeOf, p)
				if ok and nm then
					local _, _, rk = eyeStatus(tostring(nm))
					if rk then
						local d = (root(p.Character).Position - r.Position).Magnitude
						if not pr or rk < pr or (rk == pr and d < pd) then pl, pr, pd = p.Character, rk, d end
					end
				end
			end
		end
	end
	if pl and (not dr or pr < dr or (pr == dr and pd < dd)) then attack(pl); return end
	if drop then
		local f = eyeFail[drop] or { n = 0 }
		eyeFail[drop] = f
		if (CFG.EyePick or "key") == "wait" then   -- fica parado esperando voce pegar (60s, depois pula)
			f.w = f.w or os.clock()
			Core.eyeGo(drop)
			if os.clock() - f.w > 60 and drop.Parent then f.w = nil; f.skip = os.clock() + 90; note("olho: ninguem pegou em 60s; pulo por 90s") end
			return
		end
		Core.eyeGo(drop); f.n += 1
		if f.n >= 4 and drop.Parent then   -- 4 tentativas e o olho continua la: pula por 90s e segue para o proximo
			f.n = 0; f.skip = os.clock() + 90
			note("olho: nao consegui pegar (" .. tostring(drop.Name) .. "); pulo por 90s")
		end
		return
	end
	if CFG.EyesFromMadara then
		local t = nearest(enemies(false), 1e5, function(m) return matchAny(m.Name, MADARA) end)
		if t then attack(t) end
	end
end }

-- aviso + caca de players com Rinnegan / Mangekyo (prioridade): bolsa -> mata -> pega o olho -> volta as tarefas
do
local RANKN = { "Rinnegan", "Mangekyo Eterno", "Mangekyo" }
local function strRank(str)
	if type(str) ~= "string" or #str > 80 then return nil end
	local ok, _, rk = eyeStatus(str)
	if ok and rk and rk <= 3 then return rk end
	return nil
end
local function playerEye(p)   -- rank 1..3 ou nil. CFG.EyeOf (UNKNOWN) tem prioridade; senao heuristica pelo que replica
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
	for _, t in ipairs(out) do   -- desempate: perto E sem grupo em volta
		local pr = root(t.p.Character)
		t.cost = t.dist + (pr and Smart.crowd(t.p.Character, pr.Position) or 0) * 40
	end
	table.sort(out, function(a, b) if a.rank ~= b.rank then return a.rank < b.rank end return a.cost < b.cost end)
	return out
end
local hunt, huntSkip, alerted, scanAt = { state = "idle" }, {}, {}, 0
local huntAsk = { ok = {}, ask = {} }
local function setKey(name, down)
	local ok, code = pcall(function() return Enum.KeyCode[DIGITS[name] or string.upper(name)] end)
	if ok and code then pcall(function() game:GetService("VirtualInputManager"):SendKeyEvent(down, code, false, game) end) end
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
			if ls ~= "off" and ls ~= "monitor" then return end   -- escondido esperando a idade: so avisa
			for _, t in ipairs(list) do
				if not retreatBusy and (huntSkip[t.p] or 0) < now and alive(t.p.Character) and root(t.p.Character) then
					if huntAsk.ok and huntAsk.ok[t.p] then huntAsk.ok[t.p] = nil; begin(t, now); return end   -- jogador autorizou
					if (huntAsk.ask[t.p] or 0) < now then   -- so pergunta; nao faz nada sem o SIM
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
			if ensureBag() or now - hunt.bagT > 20 then hunt.state = "kill"; hunt.t0 = now end
			return
		end
		if hunt.state == "kill" then
			local c = p.Character
			if c and alive(c) and root(c) then
				hunt.last = root(c).Position
				attack(c)   -- nunca desiste: so sai quando o alvo morre ou deixa o jogo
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
							for _, k in ipairs(CFG.JutsuKeys) do tapKey(k); task.wait(0.08) end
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
		-- padrao (TESTAR): cada ativacao do modo (E) conta p/ upar. Liga, luta EyeCycle s, e so entao liga de novo quando o rotulo mostrar pronto
		local tgt = nearest(enemies(false), CFG.Range)
		if tgt then attack(tgt) end
		local st = Mode.state()
		if st == "ready" or (st == "unknown" and os.clock() - Mode.at > (CFG.EyeCycle or 8) + 2) then Mode.press() end
	end }

-- genes: morre -> (menu Jogar) -> escolhe a vila -> le o painel "Eu" -> repete ate vir o desejado; raros (Rinnegan, Otsutsuki, 8 Portoes) so avisam e param
local Genes = { n = 0, st = "idle", last = "-", src = "-", ui = nil }
do
local NONE = { nenhum = true, nenhuma = true, none = true, no = true, nao = true, ["0"] = true, ["-"] = true, [""] = true }
local function noneVal(v) return v == nil or NONE[normName(v)] == true end

function Genes.status(s)
	Genes.msg = s
	if Genes.ui then pcall(Genes.ui, string.format("Tentativas %d  |  %s", Genes.n, s)) end
end

function Genes.read()   -- { blob, rin, f, src } ou nil (nunca inventa)
	if CFG.GeneReader then
		local ok, v = pcall(CFG.GeneReader)
		if ok and v ~= nil and tostring(v) ~= "" then return { blob = tostring(v), src = "leitor" } end
	end
	local f = HUD.eu()
	local opened = false
	if (not f or not f.vis) and CFG.GeneOpenKey and CFG.GeneOpenKey ~= "" then
		tapKey(CFG.GeneOpenKey); task.wait(0.8)
		f = HUD.eu()
		opened = f ~= nil and f.vis
	end
	local r
	if f then
		local v = f.vals
		local blob = (v.cla or "") .. " " .. (v.atributo or "")
		local hasRin = v.rinnegan ~= nil and not noneVal(v.rinnegan)
		if hasRin then blob = blob .. " rinnegan " .. v.rinnegan end
		r = { blob = blob, rin = hasRin and v.rinnegan or nil, f = f, src = f.vis and "painel Eu" or "painel Eu (fechado)" }
	end
	if opened then tapKey(CFG.GeneOpenKey) end
	if r then return r end
	local oh = HUD.overhead(LP)
	if oh and oh.clan then return { blob = oh.clan, src = "nome em cima da cabeca (so cla)" } end
	return nil
end

function Genes.isRare(r)
	if r.rin then return true, "Rinnegan" end
	if matchAny(r.blob or "", CFG.GeneRare) then return true, "raro" end
	return false
end

function Genes.kill()
	local h, c = hum(), LP.Character
	if not (h and c) then return end
	if CFG.RerollAction then pcall(CFG.RerollAction); return end
	local m = Genes.method or ((CFG.GeneMethod or 0) > 0 and CFG.GeneMethod) or 4
	Genes.method = m
	Core.event("genes: matando (metodo " .. m .. ")")
	if m == 1 then h.Health = 0
	elseif m == 2 then pcall(function() h:ChangeState(Enum.HumanoidStateType.Dead) end)
	elseif m == 3 then pcall(function() c:BreakJoints() end)
	else
		local r = root(c)
		if r then r.CFrame = CFrame.new(r.Position.X, (Workspace.FallenPartsDestroyHeight or -500) - 80, r.Position.Z) end
	end
end

local function alertGene(why, blob)
	local msg = "GENE " .. why .. ": " .. tostring(blob)
	note(msg); print("[NC genes] " .. msg)
	eyeAlertHook(msg, 600)
end

function Genes.step()
	local now = os.clock()
	local sc = Spawn.scan()
	if sc and sc.visible then   -- tela "Escolha sua aldeia"
		if now - (Genes.clickAt or 0) > 3 then
			Genes.clickAt = now; Genes.clicks = (Genes.clicks or 0) + 1
			local _, nm = Spawn.pick(sc, Genes.clicks > 2)
			Genes.status("vila: " .. tostring(nm))
		end
		Genes.char = nil
		return
	end
	Genes.clicks = 0
	local c = LP.Character
	if not (c and alive(c) and root(c)) then   -- morto / menu inicial
		Genes.deadAt = Genes.deadAt or now
		if Genes.st == "dying" and Genes.killAt and now - Genes.killAt > 6 and c and c.Parent and now - (Genes.escAt or 0) > 3 and not Spawn.menuBtn() then
			-- parece morto aqui, mas nenhum menu/tela de vilas apareceu: o servidor nao registrou a morte. Troca de metodo.
			Genes.escAt = now
			Genes.kills = (Genes.kills or 0) + 1
			if Genes.kills > 8 then
				note("genes: o servidor nao registra a morte com nenhum metodo (8 tentativas). Parei; escolha outro metodo ou configure CFG.RerollAction")
				byId.genes.request_off = true; return
			end
			Genes.method = ((Genes.method or 4) % 4) + 1; Genes.killAt = now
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
	if c ~= Genes.char then   -- vida nova (ou a primeira): espera estabilizar e le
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
			Genes.method = ((Genes.method or 4) % 4) + 1; Genes.killAt = now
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
	if Genes.prevBlob == r.blob and now - Genes.bornAt < 8 then return end   -- igual ao da vida anterior logo apos nascer: pode ser painel velho, espera e le de novo
	Genes.n += 1
	Genes.last, Genes.src = r.blob, r.src
	Genes.hist = Genes.hist or {}
	Genes.hist[#Genes.hist + 1] = r.blob
	if #Genes.hist > 200 then table.remove(Genes.hist, 1) end
	Genes.seen = Genes.seen or {}
	Genes.seen[r.blob] = (Genes.seen[r.blob] or 0) + 1
	local wanted = #CFG.WantedGenes > 0 and matchAny(r.blob, CFG.WantedGenes)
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
end

def { id = "genes", label = "Auto good genes (morre e renasce)", every = 0.4,
	gate = function()
		if #CFG.WantedGenes == 0 and not CFG.GeneStopRare then return "genes: informe os genes desejados (aba Genes) ou ligue 'parar nos raros'" end
		if os.clock() - (Genes.armed or -99) > 20 then   -- confirmacao: morrer pode apagar o personagem de vez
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

------------------------------------------------------------------ EXTRAS
local Lighting = game:GetService("Lighting")
local conns = {}
conns[#conns + 1] = LP.CharacterAdded:Connect(function()
	Mode.on = false
	task.wait(1)
	local f = byId.fly
	if f and f.on then f.stop(); f.start() end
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
		nc.c = RS.Stepped:Connect(function()
			local c = LP.Character; if not c then return end
			for _, p in ipairs(c:GetDescendants()) do
				if p:IsA("BasePart") and p.CanCollide then nc.orig[p] = true; p.CanCollide = false end
			end
		end)
	end,
	stop = function()
		if nc.c then nc.c:Disconnect(); nc.c = nil end
		for p in pairs(nc.orig or {}) do if p.Parent then p.CanCollide = true end end   -- devolve a colisao que o noclip tirou
		nc.orig = nil
	end }

local sp = {}
def { id = "speed", label = "Velocidade / pulo", every = 0.1,
	start = function()
		local h = hum()
		if h then sp.ws, sp.jp, sp.uj = h.WalkSpeed, h.JumpPower, h.UseJumpPower end
	end,
	step = function()
		local h = hum()
		if h then h.UseJumpPower = true; h.WalkSpeed = CFG.WalkSpeed; h.JumpPower = CFG.JumpPower end
	end,
	stop = function()
		local h = hum()
		if h and sp.ws then h.WalkSpeed = sp.ws; h.JumpPower = sp.jp; h.UseJumpPower = sp.uj end
	end }

local ij = {}
def { id = "infjump", label = "Pulo infinito",
	start = function()
		ij.c = UIS.JumpRequest:Connect(function()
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
		Lighting.Brightness = 2; Lighting.ClockTime = 14; Lighting.FogEnd = 1e6
		Lighting.GlobalShadows = false; Lighting.Ambient = Color3.new(1, 1, 1)
	end,
	stop = function() if fb.o then for k, v in pairs(fb.o) do Lighting[k] = v end end end }

local af = {}
def { id = "antiafk", label = "Anti-AFK",
	start = function()
		local vu = game:GetService("VirtualUser")
		af.c = LP.Idled:Connect(function() vu:CaptureController(); vu:ClickButton2(Vector2.new()) end)
	end,
	stop = function() if af.c then af.c:Disconnect(); af.c = nil end end }

local nesp = {}
local function nespDrop(m)
	local o = nesp[m]
	if o then pcall(function() o.hl:Destroy(); o.bb:Destroy() end); nesp[m] = nil end
end
function nespClear() for m in pairs(nesp) do nespDrop(m) end end
def { id = "esp_npc", label = "ESP NPCs / bosses", every = 0.5, stop = nespClear, step = function()
	local me, seen, count, bp = root(), {}, 0, bossPats()
	for _, m in ipairs(enemies(false)) do
		if not Players:GetPlayerFromCharacter(m) and count < 60 then
			count += 1; seen[m] = true
			local isBoss = matchAny(m.Name, bp)
			local o = nesp[m]
			if not o then
				local hl = Instance.new("Highlight")
				hl.FillTransparency = 0.75; hl.Adornee = m; hl.Parent = espHost() or m
				local bb = Instance.new("BillboardGui")
				bb.Size = UDim2.fromOffset(170, 32); bb.AlwaysOnTop = true
				bb.StudsOffset = Vector3.new(0, 3.5, 0); bb.Adornee = root(m); bb.Parent = espHost() or root(m)
				local tl = Instance.new("TextLabel")
				tl.Size = UDim2.fromScale(1, 1); tl.BackgroundTransparency = 1; tl.TextScaled = true
				tl.TextStrokeTransparency = 0; tl.Parent = bb
				o = { hl = hl, bb = bb, tl = tl }; nesp[m] = o
			end
			local col = isBoss and Color3.fromRGB(255, 140, 0) or Color3.fromRGB(255, 220, 60)
			o.hl.OutlineColor = col; o.tl.TextColor3 = col
			local h = hum(m)
			local dist = me and math.floor((root(m).Position - me.Position).Magnitude) or 0
			o.tl.Text = string.format("%s%s [%d] %dm", isBoss and "BOSS " or "", m.Name,
				h and math.floor(h.Health) or 0, dist)
		end
	end
	for m in pairs(nesp) do
		if not seen[m] or not m.Parent then nespDrop(m) end
	end
end }

end

------------------------------------------------------------------ ENGINE
local refreshUI = function() end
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
			f.on = false; pcall(function() if f.stop then f.stop() end end)   -- start falhou: desfaz o que ja tinha criado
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
						if f.errs == 1 or f.errs % 25 == 0 then warn("[NC] " .. f.id .. ": " .. tostring(e)) end
						if f.errs >= (CFG.ErrStop or 12) then   -- erro repetido: para a rotina em vez de insistir
							f.request_off = true
							Core.event("AUTO-STOP " .. f.id .. " (" .. f.errs .. " erros seguidos)")
							note(f.label .. ": desligado apos " .. f.errs .. " erros seguidos (Debug > Registro de erros)")
						else
							task.wait(math.min(4, 0.15 * f.errs))
						end
					end
					if f.request_off then setFeature(f, false); break end
					task.wait(f.every or 0.25)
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

------------------------------------------------------------------ DUMP / REMOTE LOG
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
	print(txt)
	if writefile then pcall(writefile, "NinjaCiv_dump.txt", txt) end
	if setclipboard then pcall(setclipboard, txt) end
	note("Dump pronto (console" .. (writefile and ", NinjaCiv_dump.txt" or "") .. (setclipboard and ", clipboard" or "") .. ")")
end

local logOn, hooked, learning = false, false, false
local learnData = {}
local learnLast
local macro = {}
local function fmtArg(v)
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
		if (logOn or learning) and (m == "FireServer" or m == "InvokeServer") and not (checkcaller and checkcaller()) then
			local args = table.pack(...)
			pcall(function()
				if logOn then
					local parts = {}
					for i = 1, args.n do parts[i] = fmtArg(args[i]) end
					print(string.format("[NC remote] %s:%s(%s)", self:GetFullName(), m, table.concat(parts, ", ")))
				end
				if learning then
					local e = learnData[self]
					if not e then e = { n = 0 }; learnData[self] = e end
					e.n += 1; e.args = args; learnLast = { r = self, args = args }
				end
			end)
		end
		if (m == "FireServer" or m == "InvokeServer") and Guide.active and Guide.active() and CFG.GuideArgs and not (checkcaller and checkcaller()) then
			local args = table.pack(...)
			local ok, changed = pcall(Guide.rewrite, args)
			if ok and changed then return old(self, table.unpack(args, 1, args.n)) end
		end
		return old(self, ...)
	end))
	hooked = true
	return true
end
local function setRemoteLog(on)
	if on and not ensureHook() then return end
	logOn = on
	note("Remote log " .. (on and "ON" or "OFF"))
end

-- Aprende o remote de ataque: voce ataca na mao durante N segundos; o remote mais disparado vira CFG.AttackRemote
-- e os argumentos capturados viram o modelo de CFG.AttackArgs (Models com Humanoid -> alvo, Vector3/CFrame -> posicao do alvo).
-- Heuristica: confira o resultado no console e nos testes em jogo.
local function installAttack(remote, tpl)
	CFG.AttackRemote = remote
	CFG.AttackArgs = function(target)
		local out = {}
		for i = 1, tpl.n do
			local v, t = tpl[i], typeof(tpl[i])
			if t == "Instance" then
				if v:IsA("Model") and v ~= LP.Character and v:FindFirstChildOfClass("Humanoid") then out[i] = target
				elseif v:IsA("BasePart") and not (LP.Character and v:IsDescendantOf(LP.Character)) then
					out[i] = target:FindFirstChild(v.Name) or root(target)
				else out[i] = v end
			elseif t == "Vector3" then out[i] = root(target).Position
			elseif t == "CFrame" then out[i] = root(target).CFrame
			else out[i] = v end
		end
		return table.unpack(out, 1, tpl.n)
	end
end
local autoTries = 0
function autoLearnAttack(target)   -- o clique do script faz o JOGO disparar o remote de ataque: captura o que cita o alvo
	if CFG.AttackRemote or autoTries >= 4 or learning or not ensureHook() then return end
	autoTries += 1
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
		if bestR then installAttack(bestR, bestE.args); note("ataque auto-aprendido: " .. bestR.Name) end
	end)
end

local function learnAttack(secs)
	if not ensureHook() then return end
	learnData = {}; learning = true
	note("Aprendendo: ataque um inimigo por " .. secs .. "s (de novo e de novo)")
	task.spawn(function()
		task.wait(secs)
		learning = false
		local best, bn
		for r, e in pairs(learnData) do
			print(string.format("[NC learn] %s x%d", r:GetFullName(), e.n))
			if not bn or e.n > bn then best, bn = r, e.n end
		end
		if not best then note("Aprendizado: nenhum FireServer capturado"); return end
		local tpl = learnData[best].args
		local parts = {}
		for i = 1, tpl.n do parts[i] = fmtArg(tpl[i]) end
		print("[NC learn] escolhido: " .. best:GetFullName() .. "(" .. table.concat(parts, ", ") .. ")")
		installAttack(best, tpl)
		note("Ataque aprendido: " .. best.Name .. " (confira no console)")
	end)
end
-- Grava a ULTIMA acao (FireServer) feita na mao em N segundos e repete em loop (crafting, treino, etc.)
local function learnMacro(secs)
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
local function learnSave(secs)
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

-- trabalhos do jogo: troca por acao gravada (remote + argumentos); "qualquer trabalho" = mesmo remote trocando o nome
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
local function canon(name)   -- nome conhecido mais parecido (tolera grafia e idioma)
	local best, bs = nil, 0
	for _, k in ipairs(known()) do
		local sc = math.max(smartScore(k, { name }), smartScore(name, { k }))
		if sc > bs then best, bs = k, sc end
	end
	return (best and bs >= CFG.FuzzyMin) and best or name
end
function Job.same(a, b)   -- "Coletora" = "Coletor"; tolera genero, plural e grafia
	if not a or not b then return false end
	local x, y = normName(a), normName(b)
	if x == y then return true end
	local function stem(t) return (string.gsub(t, "[aoes]$", "")) end
	if stem(x) == stem(y) then return true end
	return smartScore(a, { b }) >= 0.9
end
Job.seen = {}
function Job.scanSeen()   -- aprende nomes de trabalho que aparecem em cima da cabeca dos outros jogadores
	if os.clock() - (Job.seenAt or -99) < 20 then return end
	Job.seenAt = os.clock()
	for _, p in ipairs(Players:GetPlayers()) do
		local ok, oh = pcall(HUD.overhead, p)
		if ok and oh and oh.job and #oh.job < 30 then Job.seen[oh.job] = true end
	end
end
function Job.current()
	if not CFG.JobReader then   -- sem leitor: o trabalho aparece em cima da cabeca ("Coletora - 6'1")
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
function Job.ensure(fid)   -- troca para o trabalho que a funcao precisa; confere se pegou e tenta de novo uma vez
	if not CFG.AutoJob then return true end
	local need = Job.need(fid)
	if not need then return true end
	local cur = Job.current()
	if Job.same(cur, need) then return true end
	if not cur and Job.last == need then return true end
	if Job.lastTry == need and os.clock() - (Job.switchAt or 0) < 4 then return false end   -- nao fica trocando em loop
	for _ = 1, 2 do
		Job.switchAt = os.clock(); Job.lastTry = need
		if not Job.switch(need) then return false end
		Job.last = need
		local reads = false
		for _ = 1, 8 do
			task.wait(0.5)
			local c = Job.current()
			if c then reads = true; if Job.same(c, need) then return true end end
		end
		if not reads then task.wait(1); return true end   -- nao da pra conferir: confia na troca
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
	print(txt)
	if setclipboard then pcall(setclipboard, txt) end
	note("Analise de trabalhos pronta (console / clipboard)")
end
function Job.forget() acts = {}; CFG.JobActs = {}; note("trocas de trabalho gravadas apagadas") end
end

-- ataque de baixo da terra: fica embaixo do alvo, sobe so p/ golpear/usar jutsu e desce de novo
do
local ug = { on = false, tok = 0 }
local function enter(r)
	if ug.on then return end
	ug.on = true; ug.last = os.clock()
	ug.noclipWas = byId.noclip.on
	setFeature(byId.noclip, true)
	local bv = Instance.new("BodyVelocity")
	bv.MaxForce = Vector3.one * 1e9; bv.Velocity = Vector3.zero; bv.Parent = r
	ug.bv = bv
	ug.hb = RS.Heartbeat:Connect(function() if os.clock() - ug.last > 4 then UG.release() end end)
end
function UG.isOn() return ug.on end
function UG.release()
	if not ug.on then return end
	ug.on = false
	if ug.hb then ug.hb:Disconnect(); ug.hb = nil end
	if ug.bv then ug.bv:Destroy(); ug.bv = nil end
	if not ug.noclipWas then setFeature(byId.noclip, false) end
	local r = root()
	if r and ug.surf then r.CFrame = ug.surf end
end
function UG.surface(tr)
	local r = root(); if not r then return end
	enter(r)
	ug.last = os.clock(); ug.tok += 1
	ug.surf = CFrame.lookAt(tr.Position - tr.CFrame.LookVector * CFG.NearDist, tr.Position)
	if (r.Position - ug.surf.Position).Magnitude > 4 then r.CFrame = ug.surf   -- ja esta no ponto: nao teleporta de novo
	else CFG.tpS.skip += 1 end
	if ug.bv then ug.bv.Velocity = Vector3.zero end
end
function UG.hide(tr)
	local r = root()
	if not (r and ug.on and tr.Parent) then return end
	-- profundidade medida a partir do CHAO (alvo pulando/no ar nao deixa voce raso) e nunca abaixo do limite do void
	local y = tr.Position.Y - 3
	pcall(function()
		local rp = RaycastParams.new()
		rp.FilterType = Enum.RaycastFilterType.Exclude
		rp.FilterDescendantsInstances = { LP.Character, tr.Parent }
		local hit = Workspace:Raycast(tr.Position, Vector3.new(0, -400, 0), rp)
		if hit then y = hit.Position.Y end
	end)
	y = math.max(y - CFG.AttackDepth, Workspace.FallenPartsDestroyHeight + 30)
	local dest = Vector3.new(tr.Position.X, y, tr.Position.Z)
	if (r.Position - dest).Magnitude < 6 then return end   -- ja esta la: nao teleporta de novo
	r.CFrame = CFrame.new(dest)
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

-- ataques teleguiados: jutsus e golpes (do script ou seus) miram no alvo na hora do disparo
do
local mouse, mouseHooked, conn1, conn2
function Guide.active()
	local now = os.clock()
	return Guide.on and (CFG.AimOn or (CFG.GuideScript and now < Guide.winScript) or (CFG.GuideManual and now < Guide.winManual))
end
function Guide.find()   -- jogador do aimbot: pelo nome (parcial, sem acento, tolera erro) ou o mais perto
	local r = root(); if not r then return nil end
	local q = normName(CFG.AimName or "")
	local best, bs
	for _, p in ipairs(Players:GetPlayers()) do
		local c = p.Character
		local tr = c and root(c)
		if p ~= LP and tr and alive(c) then
			local d = (tr.Position - r.Position).Magnitude
			local sc
			if q == "" then
				if d <= CFG.GuideRange then sc = -d end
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
	return best
end
function Guide.pick()
	local now = os.clock()
	if now - Guide.tAt < 0.1 then return Guide.t end
	Guide.tAt = now
	local r, cam = root(), Workspace.CurrentCamera
	if not (r and cam) then Guide.t = nil; return nil end
	if CFG.AimOn then   -- aimbot: o alvo escolhido tem prioridade sobre qualquer outro
		local t = Guide.find()
		Guide.t = t
		local tr = t and root(t)
		if tr then Guide.aim, Guide.part = tr.Position + tr.AssemblyLinearVelocity * CFG.GuideLead, tr
		else Guide.aim, Guide.part = nil, nil end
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
function Guide.rewrite(args)
	local t = Guide.pick()
	local tr, r = t and root(t), root()
	if not (tr and r) then return false end
	local aim = tr.Position + tr.AssemblyLinearVelocity * CFG.GuideLead
	local changed = false
	for i = 1, args.n do
		local v, ty = args[i], typeof(args[i])
		if ty == "Vector3" then
			args[i] = (v.Magnitude <= 2) and (aim - r.Position).Unit or aim; changed = true
		elseif ty == "CFrame" then
			args[i] = ((v.Position - r.Position).Magnitude < 15) and CFrame.lookAt(v.Position, aim) or CFrame.new(aim); changed = true
		elseif ty == "Instance" then
			if v:IsA("BasePart") and not (LP.Character and v:IsDescendantOf(LP.Character)) and not v:IsDescendantOf(LP.Backpack) then
				args[i] = tr; changed = true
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
		if self == mouse and Guide.on and CFG.GuideMouse and Guide.aim and (k == "Hit" or k == "Target")
			and Guide.active() and not (checkcaller and checkcaller()) then
			if k == "Hit" then return CFrame.new(Guide.aim) end
			return Guide.part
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
				for _, k in ipairs(CFG.JutsuKeys) do if i.KeyCode.Name == (DIGITS[k] or string.upper(k)) then hit = true end end
				if CFG.ModeKey and i.KeyCode.Name == string.upper(CFG.ModeKey) then hit = true end
			end
			if hit then Guide.winManual = os.clock() + 0.7 end
		end)
		conn2 = RS.RenderStepped:Connect(function()
			if (CFG.GuideCamera or CFG.AimOn) and Guide.active() and Guide.aim then
				local cam = Workspace.CurrentCamera
				if cam then cam.CFrame = CFrame.lookAt(cam.CFrame.Position, Guide.aim) end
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

local function nameCats()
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
local function universe()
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
local function topNames(names, pats)
	local list = {}
	for _, n in ipairs(names) do
		local sc = smartScore(n, pats)
		if sc >= 0.5 then list[#list + 1] = { n, sc } end
	end
	table.sort(list, function(a, b) return a[2] > b[2] end)
	return list
end
local function analyzeNames(adopt)
	local names, lines, adopted = universe(), {}, 0
	for _, cat in ipairs(nameCats()) do
		local list = topNames(names, cat.pats)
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
	print(txt)
	if setclipboard then pcall(setclipboard, txt) end
	note(adopt and (adopted .. " nome(s) adotado(s) (veja o console)") or "Analise de nomes pronta (console / clipboard)")
end
local learnCatI = 1
local function learnCatLabel() local c = nameCats(); return c[((learnCatI - 1) % #c) + 1] end
local function learnNear()   -- associa o que esta na mao / perto de voce a categoria escolhida
	local cat = learnCatLabel()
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
local function forgetNames() CFG.Learned = {}; bumpNames(); note("nomes aprendidos apagados") end

local function learnBag(secs)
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

-- Procura idade e familia em atributos/Values do seu Player e Character (nomes exatos conhecidos).
local AGE_P = { "age", "idade", "player age", "character age", "char age", "anos" }
local GENE_P = { "gene", "family", "clan", "bloodline", "kekkei genkai" }
local function agePrimaryName(k)   -- nomes colados em minusculas ("playerage", "charage")
	local n = string.lower(k)
	if n == "age" or n == "idade" then return true end
	if #n > 14 or not string.find(n, "age$") then return false end
	for _, bad in ipairs({ "image", "page", "stage", "damage", "message", "usage", "storage", "village", "voyage", "garage", "average" }) do
		if string.find(n, bad, 1, true) then return false end
	end
	return true
end
local function autodetect()
	local cands: { any } = {}
	local JOB_P = { "job", "trabalho", "profession", "profissao", "occupation", "ocupacao" }   -- {kind, score, label, get, name, attr}
	local function consider(name, val, label, getter, attr)
		local sa = math.max(smartScore(name, AGE_P), agePrimaryName(name) and 0.9 or 0)
		local sg = smartScore(name, GENE_P)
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
	for _, m in ipairs(msgs) do print("[NC detect] " .. m) end
	note(#msgs .. " achado(s): " .. msgs[1])
	refreshUI()
end

-- config persistente
local HttpService = game:GetService("HttpService")
local CFG_FILE = "NinjaCiv_cfg.json"
local PERSIST = { "Range", "PvpRange", "FlySpeed", "WalkSpeed", "JumpPower", "MinTomoe", "SmoothTP", "TPSpeed",
	"TargetMode", "WantedGenes", "SpawnVillage", "GeneRare", "GeneStopRare", "GeneOpenKey", "GeneSettle", "GeneMax", "ModeEvery", "EyeCycle", "WeaponPattern", "SkipTeam", "FarmCooldown", "AgeAttribute", "StealthRadius", "StealthResume", "StealthFlee", "AttackInterval", "RetreatBelow", "ESPMaxDist", "VacuumRadius", "Theme", "FuzzyMin", "UndergroundAttack", "AttackDepth", "SurfaceTime", "GuideScript", "GuideManual", "GuideMouse", "GuideArgs", "GuideCamera", "GuidePick", "GuideRange", "GuideLead", "RetreatBelow", "RetreatResume", "AimCamera", "AutoRelax", "JobNames", "JobActs", "JobFor", "AutoJob", "TestStatus", "HuntEyes", "JutsuSpam", "ChakraLow", "ChakraResume", "ChargeKey", "Learned", "Goals", "TargetAge", "HideDepth", "StealthMode", "EyeBagPattern", "UIScale", "JutsuKeys", "MacroInterval", "UseMode", "EyeNear", "EyePick", "EspMinTomoe", "AimName", "EyeEspDist", "EyeEspHL", "EyeEspAlert", "EyeKinds", "SafeFlySpeed", "GeneMethod" }
local function saveCfg()
	if not writefile then note("executor sem writefile"); return end
	local t = {}
	for _, k in ipairs(PERSIST) do t[k] = CFG[k] end
	t.Ignore = {}
	for n in pairs(CFG.Ignore) do t.Ignore[#t.Ignore + 1] = n end
	local ok, e = pcall(function() writefile(CFG_FILE, HttpService:JSONEncode(t)) end)
	note(ok and "Config salva" or ("Erro ao salvar: " .. tostring(e)))
end
local function loadCfg(quiet)
	if not (isfile and readfile and isfile(CFG_FILE)) then if not quiet then note("sem arquivo de config") end return end
	local ok, t = pcall(function() return HttpService:JSONDecode(readfile(CFG_FILE)) end)
	if not ok or type(t) ~= "table" then note("config invalida"); return end
	for _, k in ipairs(PERSIST) do if t[k] ~= nil then CFG[k] = t[k] end end
	bumpNames()
	CFG.Ignore = {}
	for _, n in ipairs(t.Ignore or {}) do CFG.Ignore[n] = true end
	if not quiet then note("Config carregada (reabra o painel para atualizar sliders)") end
end

------------------------------------------------------------------ VILLAGES / BRING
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
local function byName()   -- nomes parecidos com "vila" (EN/PT); os nomes mudam por servidor, entao e so uma pista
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
local function clusters()   -- sem nomes: agrupa as pecas do mapa em areas densas (predios pesam mais) e pega as 4 maiores e distantes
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
local function labelOf(cand)   -- nome escrito em cima da construcao (BillboardGui/SurfaceGui/TextLabel)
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
local function townHalls()   -- toda vila tem 1 prefeitura: acha todas e le o nome que aparece em cima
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
	for _, v in ipairs(out) do   -- ate 4, longe uma da outra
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
local function playerVillages()   -- nome da vila (em cima dos players) -> posicoes dos membros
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
local function byBillboard()   -- a prefeitura tem so o nome da vila escrito grande em cima (ex.: "tenju"), igual em todas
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
	for _, v in ipairs(cands) do   -- ate 4, longe uma da outra
		local far = true
		for _, o in ipairs(pick) do
			if (o.cf.Position - v.cf.Position).Magnitude < 250 or normName(o.name) == normName(v.name) then far = false; break end
		end
		if far then pick[#pick + 1] = v; if #pick >= 4 then break end end
	end
	return pick
end
local function applyNames(list)   -- nomes reais: tela de escolha da vila + nome em cima dos players (+ Kage)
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
	for _, v in ipairs(list) do   -- 1) o nome achado ja parece um dos conhecidos
		local bi, bs = nil, 0
		for i, n in ipairs(known) do
			if not used[i] then local sc = smartScore(v.name, { n }); if sc > bs then bi, bs = i, sc end end
		end
		if bi and bs >= 0.85 then v.name = known[bi]; used[bi] = true; v.named = true end
	end
	for _, v in ipairs(list) do   -- 2) o membro mais perto da prefeitura diz de que vila ela e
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
	for _, i in ipairs(free) do   -- 3) vila conhecida sem prefeitura achada: usa a posicao media dos membros
		local n = known[i]
		local e = pv[n]
		if e and not used[i] and #list < 4 then
			list[#list + 1] = { name = n, cf = CFrame.new(e.sum / e.n), named = true, approx = true }
		end
	end
	for _, v in ipairs(list) do v.kage = Spawn.kages[v.name] end
end
function scanVillages(force)   -- retorna lista, metodo. Sempre sao 4: prefeituras (nome em cima), depois nomes, spawns, agrupamento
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
			else   -- completa as que faltam com os outros metodos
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

------------------------------------------------------------------ UI
loadCfg(true)
if CFG.TargetMode ~= "lowhp" then CFG.TargetMode = "smart" end   -- config antiga ("near" era o padrao) passa a usar a escolha inteligente
CFG.AttackDepth = math.max(CFG.AttackDepth or 0, 45)   -- config antiga (14) deixava muito visivel
CFG.HuntEyes = false; CFG.GuideManual = false   -- nada automatico ao iniciar, mesmo com config antiga salva
local T = {
	bg = Color3.fromRGB(6, 9, 7), panel = Color3.fromRGB(11, 18, 13), item = Color3.fromRGB(15, 26, 18),
	hover = Color3.fromRGB(22, 46, 28), accent2 = Color3.fromRGB(0, 140, 62),
	accent = Color3.fromRGB(0, 230, 100), on = Color3.fromRGB(0, 255, 120), off = Color3.fromRGB(38, 48, 41),
	text = Color3.fromRGB(226, 255, 236), muted = Color3.fromRGB(105, 150, 118), bad = Color3.fromRGB(240, 80, 80),
}
local ui, refreshV = {}, nil
local setOpen
local THEMES = {
	Doom = { Color3.fromRGB(0, 230, 100), Color3.fromRGB(0, 140, 62) },
	Neon = { Color3.fromRGB(57, 255, 20), Color3.fromRGB(0, 190, 120) },
	Toxico = { Color3.fromRGB(170, 255, 0), Color3.fromRGB(20, 160, 90) },
	Esmeralda = { Color3.fromRGB(16, 210, 150), Color3.fromRGB(0, 120, 110) },
	Sangue = { Color3.fromRGB(235, 60, 70), Color3.fromRGB(120, 20, 30) },
}
local THEME_ORDER = { "Doom", "Neon", "Toxico", "Esmeralda", "Sangue" }
local accents, accentFns = {}, {}
local function A(inst, prop, which)
	accents[#accents + 1] = { inst = inst, prop = prop, which = which or "accent" }
	return inst
end
local DESC = {
	guide = "Jutsus e golpes miram no alvo na hora do disparo: mouse, camera e remotes (nao persegue depois que o golpe sai)",
	eyewatch = "Avisa na tela quando um player tem Rinnegan/Mangekyo; com a caca ligada faz a bolsa, mata, pega o olho e volta",
	god = "Mantem a vida cheia (so no cliente)", fly = "Voo livre: WASD, Espaco sobe, Ctrl desce",
	esp = "Nome, vida, distancia e idade dos players", kill = "Ataca o inimigo mais perto no raio",
	farm_wood = "Coleta madeira (prompt/clique)", farm_stone = "Coleta pedra pequena", farm_bone = "Coleta ossos",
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
	legacy = "Metas prontas: esconde no subsolo ate a idade alvo",
}

local function mk(class, props, parent)
	local o = Instance.new(class)
	for k, v in pairs(props) do o[k] = v end
	o.Parent = parent
	return o
end
local function round(o, r) mk("UICorner", { CornerRadius = UDim.new(0, r or 8) }, o) end
local function layout(parent, pad) mk("UIListLayout", { Padding = UDim.new(0, pad or 4), SortOrder = Enum.SortOrder.LayoutOrder }, parent) end

local gui = doomGui("DOOMV2")

local main = mk("Frame", { Size = UDim2.fromOffset(330, 410), Position = UDim2.fromOffset(60, 80),
	BackgroundColor3 = T.bg, BorderSizePixel = 0, Active = true }, gui)
round(main, 12)
A(mk("UIStroke", { Color = T.accent, Thickness = 1.5, Transparency = 0.35 }, main), "Color")
local uiscale = mk("UIScale", { Scale = math.clamp(CFG.UIScale, 0.6, 1.4) }, main)

local function hover(btn, base)
	btn.MouseEnter:Connect(function() TweenService:Create(btn, TweenInfo.new(0.1), { BackgroundColor3 = T.hover }):Play() end)
	btn.MouseLeave:Connect(function() TweenService:Create(btn, TweenInfo.new(0.1), { BackgroundColor3 = base }):Play() end)
end

local title = mk("Frame", { Size = UDim2.new(1, 0, 0, 36), BackgroundColor3 = T.panel, BorderSizePixel = 0 }, main)
round(title, 12)
local grad = mk("UIGradient", { Color = ColorSequence.new(T.panel, Color3.fromRGB(0, 60, 28)) }, title)
accentFns[#accentFns + 1] = function() grad.Color = ColorSequence.new(T.panel, T.accent2:Lerp(T.panel, 0.6)) end
mk("TextLabel", { Size = UDim2.new(1, -150, 1, 0), Position = UDim2.fromOffset(14, 0), BackgroundTransparency = 1,
	Text = "DOOM V2", TextColor3 = T.accent, Font = Enum.Font.GothamBlack, TextSize = 18,
	TextXAlignment = Enum.TextXAlignment.Left }, title)
mk("TextLabel", { Size = UDim2.fromOffset(110, 36), Position = UDim2.fromOffset(92, 2), BackgroundTransparency = 1,
	Text = "CULTURA NINJA", TextColor3 = T.muted, Font = Enum.Font.GothamBold, TextSize = 10, TextXAlignment = Enum.TextXAlignment.Left }, title)
do   -- linha de brilho animada embaixo do titulo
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
local counter = mk("TextLabel", { Size = UDim2.fromOffset(60, 36), Position = UDim2.new(1, -130, 0, 0), BackgroundTransparency = 1,
	Text = "0 on", TextColor3 = T.muted, Font = Enum.Font.GothamMedium, TextSize = 12 }, title)

local function isPress(i) return i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch end
local function isMove(i) return i.UserInputType == Enum.UserInputType.MouseMovement or i.UserInputType == Enum.UserInputType.Touch end

local mini = mk("TextButton", { Size = UDim2.fromOffset(40, 40), Position = UDim2.new(0, 8, 0.5, -20),
	BackgroundColor3 = T.bg, Text = "D2", TextColor3 = T.accent, Font = Enum.Font.GothamBlack, TextSize = 16,
	BorderSizePixel = 0, Visible = false }, gui)
round(mini, 20)
A(mk("UIStroke", { Color = T.accent, Thickness = 2 }, mini), "Color")
function setOpen(v) main.Visible = v; mini.Visible = not v end
mini.MouseButton1Click:Connect(function() setOpen(true) end)

local drag
title.InputBegan:Connect(function(i) if isPress(i) then drag = { start = i.Position, pos = main.Position } end end)
conns[#conns + 1] = UIS.InputChanged:Connect(function(i)
	if drag and isMove(i) then
		local d = i.Position - drag.start
		main.Position = UDim2.new(drag.pos.X.Scale, drag.pos.X.Offset + d.X, drag.pos.Y.Scale, drag.pos.Y.Offset + d.Y)
	end
end)
conns[#conns + 1] = UIS.InputEnded:Connect(function(i) if isPress(i) then drag = nil end end)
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
	if rs and isMove(i) then
		local d = (i.Position - rs.start) / uiscale.Scale
		main.Size = UDim2.fromOffset(math.clamp(rs.size.X.Offset + d.X, 300, 700), math.clamp(rs.size.Y.Offset + d.Y, 320, 800))
	end
end)
conns[#conns + 1] = UIS.InputEnded:Connect(function(i) if isPress(i) then rs = nil end end)
end

local function headBtn(text, x, color, cb)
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
	local lm, col = string.lower(msg), T.accent
	if string.find(lm, "erro", 1, true) or string.find(lm, "desligado", 1, true) or string.find(lm, "invalida", 1, true) then col = T.bad
	elseif string.find(lm, "salv", 1, true) or string.find(lm, "gravad", 1, true) or string.find(lm, "pronto", 1, true)
		or string.find(lm, "aprendid", 1, true) or string.find(lm, "obtido", 1, true) then col = T.on end
	mk("UIStroke", { Color = col, Thickness = 1.5, Transparency = 0.2 }, t)
	task.spawn(function()
		task.wait(3.5)
		pcall(function()
			TweenService:Create(t, TweenInfo.new(0.4), { BackgroundTransparency = 1, TextTransparency = 1 }):Play()
			task.wait(0.45); t:Destroy()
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
		fpsLbl.Text = math.floor(fN / fAcc + 0.5) .. " fps"
		fAcc, fN = 0, 0
		dot.BackgroundColor3 = stealthPaused and T.bad or T.on
	end
end)
end

statusLabel = mk("TextLabel", { Size = UDim2.new(1, -84, 0, 22), Position = UDim2.new(0, 8, 1, -26),
	BackgroundTransparency = 1, Text = "RightShift: mostrar/ocultar  |  atalhos nos botoes", TextColor3 = T.muted, Font = Enum.Font.Gotham,
	TextSize = 12, TextXAlignment = Enum.TextXAlignment.Left, TextTruncate = Enum.TextTruncate.AtEnd }, main)

do
local banner = mk("Frame", { Size = UDim2.new(1, -16, 0, 66), Position = UDim2.new(0, 8, 1, -98), BackgroundColor3 = T.panel,
	BorderSizePixel = 0, Visible = false, ZIndex = 20 }, main)
round(banner, 8)
mk("UIStroke", { Color = T.bad, Thickness = 2 }, banner)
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

-- tabs
local TABS = { "Combate", "Farm", "Genes", "Mover", "Seguro", "Visual", "Teleport", "Guiado", "Legado", "Jobs", "Debug" }
local tabOf = { god = "Combate", kill = "Combate", autojutsu = "Combate", stealth = "Combate", legacy = "Legado", retreat = "Combate", vacuum = "Farm", esp_item = "Visual", esp_eyes = "Visual", antifall = "Mover", macro = "Farm", pvp = "Combate", boss = "Combate",
	farm_wood = "Farm", farm_stone = "Farm", farm_bone = "Farm", farm_rope = "Farm", farm_cloth = "Farm",
	eyes = "Farm", eyelevel = "Farm", genes = "Genes", eyewatch = "Farm", guide = "Guiado",
	fly = "Mover", noclip = "Mover", speed = "Mover", infjump = "Mover",
	esp = "Visual", esp_npc = "Visual", fullbright = "Visual", antiafk = "Debug" }

local tabBar = mk("Frame", { Size = UDim2.new(1, -16, 0, 58), Position = UDim2.fromOffset(8, 44), BackgroundTransparency = 1 }, main)
mk("UIGridLayout", { CellSize = UDim2.new(1 / 6, -4, 0, 27), CellPadding = UDim2.fromOffset(4, 4), SortOrder = Enum.SortOrder.LayoutOrder }, tabBar)
local pages, tabBtns = {}, {}
for _, name in ipairs(TABS) do
	local b = mk("TextButton", { Size = UDim2.new(1 / 6, -4, 0, 27), BackgroundColor3 = T.panel, Text = name,
		TextColor3 = T.muted, Font = Enum.Font.GothamBold, TextSize = 12, BorderSizePixel = 0, AutoButtonColor = false }, tabBar)
	round(b, 7)
	tabBtns[name] = b
	local pg = mk("ScrollingFrame", { Size = UDim2.new(1, -16, 1, -168), Position = UDim2.fromOffset(8, 136),
		BackgroundTransparency = 1, BorderSizePixel = 0, ScrollBarThickness = 4, CanvasSize = UDim2.new(),
		AutomaticCanvasSize = Enum.AutomaticSize.Y, Visible = false }, main)
	layout(pg, 5)
	A(pg, "ScrollBarImageColor3")
	pages[name] = pg
end
local rowsReg, searchQ, curTab = {}, "", "Combate"
local function applySearch()
	for _, e in ipairs(rowsReg) do
		e.row.Visible = (searchQ == "") or (string.find(e.text, searchQ, 1, true) ~= nil)
	end
end
local searchBox = mk("TextBox", { Size = UDim2.new(1, -16, 0, 24), Position = UDim2.fromOffset(8, 106), BackgroundColor3 = T.panel,
	TextColor3 = T.text, PlaceholderText = "buscar funcao...", PlaceholderColor3 = T.muted, Font = Enum.Font.Gotham,
	TextSize = 12, ClearTextOnFocus = false, Text = "", BorderSizePixel = 0, TextXAlignment = Enum.TextXAlignment.Left }, main)
round(searchBox, 6)
mk("UIPadding", { PaddingLeft = UDim.new(0, 8) }, searchBox)
searchBox:GetPropertyChangedSignal("Text"):Connect(function() searchQ = string.lower(searchBox.Text); applySearch() end)
local function setTab(name)
	curTab = name
	for n, pg in pairs(pages) do pg.Visible = (n == name) end
	if name == "Teleport" and refreshV then pcall(Spawn.watch); pcall(refreshV, true) end
	for n, b in pairs(tabBtns) do
		b.BackgroundColor3 = (n == name) and T.accent or T.panel
		b.TextColor3 = (n == name) and T.bg or T.muted
	end
end
for name, b in pairs(tabBtns) do b.MouseButton1Click:Connect(function() setTab(name) end) end

-- widgets
local function addHeader(page, text)
	local h = mk("Frame", { Size = UDim2.new(1, -6, 0, 22), BackgroundTransparency = 1 }, page)
	local bar = A(mk("Frame", { Size = UDim2.fromOffset(3, 12), Position = UDim2.fromOffset(2, 5), BackgroundColor3 = T.accent,
		BorderSizePixel = 0 }, h), "BackgroundColor3")
	round(bar, 2)
	mk("TextLabel", { Size = UDim2.new(1, -12, 1, 0), Position = UDim2.fromOffset(12, 0), BackgroundTransparency = 1,
		Text = string.upper(text), TextColor3 = T.muted, Font = Enum.Font.GothamBold, TextSize = 11,
		TextXAlignment = Enum.TextXAlignment.Left }, h)
end

local strokeOf = {}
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
	strokeOf[sw] = st
	row.MouseButton1Click:Connect(onClick)
	hover(row, T.item)
	rowsReg[#rowsReg + 1] = { row = row, text = string.lower(text .. " " .. (desc or "")) }
	return sw, knob, warnL
end
local function paintSwitch(sw, knob, on)
	local ti = TweenInfo.new(0.15)
	TweenService:Create(sw, ti, { BackgroundColor3 = on and T.on or T.off }):Play()
	TweenService:Create(knob, ti, { Position = on and UDim2.fromOffset(22, 2) or UDim2.fromOffset(2, 2) }):Play()
	if strokeOf[sw] then TweenService:Create(strokeOf[sw], ti, { Transparency = on and 0.45 or 1 }):Play() end
end

local function addToggle(page, f)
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
	local n = 0
	for _, f in ipairs(features) do if f.on then n += 1 end end
	local per = {}
	for _, f in ipairs(features) do if f.on and tabOf[f.id] then per[tabOf[f.id]] = (per[tabOf[f.id]] or 0) + 1 end end
	for name, b in pairs(tabBtns) do b.Text = name .. (per[name] and (" " .. per[name]) or "") end
	counter.Text = n .. " on"
	counter.TextColor3 = n > 0 and T.on or T.muted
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
	A(mk("UIStroke", { Color = T.accent, Thickness = 1, Transparency = 0.6 }, b), "Color")
	b.MouseButton1Click:Connect(function() cb(b) end)
	hover(b, T.item)
	if page:IsA("ScrollingFrame") then rowsReg[#rowsReg + 1] = { row = b, text = string.lower(text) } end
	return b
end

local function addSlider(page, label, min, max, get, set)
	local row = mk("Frame", { Size = UDim2.new(1, -6, 0, 46), BackgroundColor3 = T.item, BorderSizePixel = 0, Active = true }, page)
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
	conns[#conns + 1] = UIS.InputChanged:Connect(function(i) if dragging and isMove(i) then upd(i.Position.X) end end)
	conns[#conns + 1] = UIS.InputEnded:Connect(function(i) if isPress(i) then dragging = false end end)
	rowsReg[#rowsReg + 1] = { row = row, text = string.lower(label) }
	show()
end

local function addList(page)
	local c = mk("Frame", { Size = UDim2.new(1, -6, 0, 0), AutomaticSize = Enum.AutomaticSize.Y, BackgroundTransparency = 1 }, page)
	layout(c, 3)
	return c
end
local function fillList(c, entries)
	for _, ch in ipairs(c:GetChildren()) do if ch:IsA("TextButton") or ch:IsA("Frame") then ch:Destroy() end end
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
		if tabOf[f.id] == tab then addToggle(pages[tab], f) end
	end
end

-- Combate
addHeader(pages.Combate, "Combate"); togglesFor("Combate")
addButton(pages.Combate, "Alvo: inteligente (clique p/ alternar)", function(b)
	CFG.TargetMode = (CFG.TargetMode == "smart") and "near" or ((CFG.TargetMode == "near") and "lowhp" or "smart")
	b.Text = "Alvo: " .. (CFG.TargetMode == "smart" and "inteligente" or (CFG.TargetMode == "near" and "mais perto" or "menos vida")) .. " (clique p/ alternar)"
end)
addButton(pages.Combate, "Aprender ataque (8s: ataque na mao)", function() learnAttack(8) end)
addSwitch(pages.Combate, "Apertar E (modo dos olhos/susanoo) ao lutar", function() return CFG.UseMode end, function(v) CFG.UseMode = v end)
addSlider(pages.Combate, "Reapertar E a cada N s se nao achar o rotulo (0 = 1x)", 0, 120, function() return CFG.ModeEvery end, function(v) CFG.ModeEvery = v end)
addInput(pages.Combate, "Teclas dos jutsus (ex.: 1, 2, 3, 4)", function() return listText(CFG.JutsuKeys) end,
	function(t) CFG.JutsuKeys = csv(t); refreshUI() end)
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
-- Farm
-- Genes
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
			note(m); print("[NC genes] " .. m)
			if r.f then for k, v in pairs(r.f.vals) do print("[NC genes]   " .. k .. " = " .. tostring(v)) end end
		else note("nao consegui ler o gene (abra o painel Eu e tente de novo)") end
	end)
end)
addButton(pages.Genes, "Metodo de morte: " .. ({ [0] = "auto (void primeiro)", "vida 0", "estado Dead", "BreakJoints", "queda no void" })[CFG.GeneMethod or 0] .. " (clique p/ alternar)", function(b)
	CFG.GeneMethod = ((CFG.GeneMethod or 0) + 1) % 5
	Genes.method = nil
	b.Text = "Metodo de morte: " .. ({ [0] = "auto (void primeiro)", "vida 0", "estado Dead", "BreakJoints", "queda no void" })[CFG.GeneMethod] .. " (clique p/ alternar)"
end)
addButton(pages.Genes, "Copiar historico de genes (estatistica)", function()
	local lines = { "tentativas: " .. tostring(Genes.n or 0) }
	local arr = {}
	for k, v in pairs(Genes.seen or {}) do arr[#arr + 1] = { k, v } end
	table.sort(arr, function(a, b) return a[2] > b[2] end)
	for _, e in ipairs(arr) do lines[#lines + 1] = e[2] .. "x  " .. e[1] end
	local txt = table.concat(lines, "\n")
	print("[NC genes]\n" .. txt)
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
	note(table.concat(out, " | ")); print("[NC vilas] " .. table.concat(out, " | "))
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
addButton(pages.Farm, "Gravar acao (faca 1x em 6s)", function() learnMacro(6); refreshUI() end)
addSlider(pages.Farm, "Intervalo da acao (x0.1s)", 2, 100, function() return CFG.MacroInterval * 10 end,
	function(v) CFG.MacroInterval = v / 10; byId.macro.every = v / 10 end)
addButton(pages.Farm, "Gravar craft da bolsa de olhos (1x em 6s)", function() learnBag(6) end)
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
-- Mover
addHeader(pages.Mover, "Movimento"); togglesFor("Mover")
addSwitch(pages.Mover, "Teleport suave (tween)", function() return CFG.SmoothTP end, function(v) CFG.SmoothTP = v end)
addSlider(pages.Mover, "Velocidade do tween", 30, 400, function() return CFG.TPSpeed end, function(v) CFG.TPSpeed = v end)
addHeader(pages.Seguro, "Sem dano + voo lento")
addSwitch(pages.Seguro, "Nao tomar dano (vida infinita)", function() return byId.god.on end, function(v) setFeature(byId.god, v) end)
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
-- Visual
addHeader(pages.Visual, "Visual"); togglesFor("Visual")
addSlider(pages.Visual, "Distancia max do ESP", 100, 5000, function() return CFG.ESPMaxDist end, function(v) CFG.ESPMaxDist = v end)
addHeader(pages.Visual, "ESP olhos")
addSlider(pages.Visual, "Olhos: distancia max (0 = sem limite)", 0, 5000, function() return CFG.EyeEspDist end, function(v) CFG.EyeEspDist = v end)
addSwitch(pages.Visual, "Contorno brilhante nos olhos raros", function() return CFG.EyeEspHL end, function(v) CFG.EyeEspHL = v end)
addSwitch(pages.Visual, "Avisar quando aparecer olho raro", function() return CFG.EyeEspAlert end, function(v) CFG.EyeEspAlert = v end)
for _, k in ipairs({ { "rin", "Rinnegan" }, { "mke", "Mangekyo Eterno" }, { "mk", "Mangekyo" }, { "byak", "Byakugan" }, { "sh", "Sharingan (3 tomoes / sem numero)" }, { "madara", "Madara (boss)" } }) do
	addSwitch(pages.Visual, "Mostrar " .. k[2], function() return CFG.EyeKinds[k[1]] ~= false end, function(v) CFG.EyeKinds[k[1]] = v end)
end
addButton(pages.Visual, "Resumo dos olhos no mapa", function()
	local e = Core.eyeSum
	if not e then note("ligue o ESP olhos primeiro"); return end
	local names = { rin = "Rinnegan", mke = "Mang. Eterno", mk = "Mangekyo", byak = "Byakugan", sh = "Sharingan", madara = "Madara" }
	local parts = {}
	for k, n in pairs(e.counts) do parts[#parts + 1] = (names[k] or k) .. " x" .. n end
	table.sort(parts)
	note(#parts == 0 and "nenhum olho no mapa agora" or (table.concat(parts, ", ") .. (e.nearest and (" | mais perto: " .. e.nearest) or "")))
end)
-- Teleport
addHeader(pages.Teleport, "Vilas")
do
local vlist
local lastV, lastVN = 0, -1
local function refreshVillages(quiet)
	if not vlist then return end
	if quiet and os.clock() - lastV < 8 then return end
	lastV = os.clock()
	local vs, how = scanVillages(not quiet)
	-- memoria da sessao: vila ja vista continua na lista mesmo se o streaming descarregar a prefeitura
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
			if it.name == name then return function() Spawn.click(it.b); task.wait(0.4); local s2 = Spawn.scan(); if s2 and s2.join then Spawn.click(s2.join) end end end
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
			if os.clock() - (Spawn.tpAt or -99) < 3 then note("teleporte em andamento; aguarde"); return end   -- sem toques repetidos
			Spawn.tpAt = os.clock()
			Spawn.back = r.CFrame   -- para o botao "Voltar"
			local dest = landAt(v.cf)
			pcall(tpTo, dest)
			task.wait(0.8)
			r = root()
			if r and (r.Position - v.cf.Position).Magnitude > 150 then   -- uma tentativa so: nao repete sozinho
				note("o servidor reverteu o teleporte para " .. v.name .. " (nao repito sozinho)")
			end
		end, text2 = born and "Nascer" or nil, cb2 = born }
		Spawn.cbs[v.name] = entries[#entries].cb
	end
	if spawnOpen then   -- vilas da tela que ainda nao tem posicao conhecida: so da p/ nascer nelas
		for _, it in ipairs(sc.items) do
			if not used[it.name] then
				entries[#entries + 1] = { text = "(sem posicao) " .. it.name .. " - " .. tostring(it.kage or "?"), cb = function() note("posicao de " .. it.name .. " desconhecida: nasca nela e use Fixar vila aqui") end,
					text2 = "Nascer", cb2 = function() Spawn.click(it.b); task.wait(0.4); local s2 = Spawn.scan(); if s2 and s2.join then Spawn.click(s2.join) end end }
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
addButton(pages.Teleport, "Ir para a MINHA vila", function()
	lastV = 0; refreshVillages(true)
	local ok, oh = pcall(HUD.overhead, LP)
	local mine = ok and oh and oh.village
	if not mine then note("nao consegui ler a minha vila (nome em cima da cabeca)"); return end
	local bestN, bs
	for nm in pairs(Spawn.cbs or {}) do
		local sc = math.max(smartScore(nm, { mine }), smartScore(mine, { nm }))
		if not bs or sc > bs then bestN, bs = nm, sc end
	end
	if bestN and bs >= 0.7 then Spawn.cbs[bestN]() else note("vila '" .. tostring(mine) .. "' nao esta na lista (Atualizar vilas)") end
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
addHeader(pages.Teleport, "Players")
local plist
addButton(pages.Teleport, "Atualizar players", function()
	local entries = {}
	for _, p in ipairs(Players:GetPlayers()) do
		if p ~= LP then
			entries[#entries + 1] = { text = "TP: " .. p.Name, cb = function()
				local r, t = root(), root(p.Character)
				if r and t then r.CFrame = t.CFrame * CFrame.new(0, 0, 3) else note("player sem personagem") end
			end, text2 = "Ver", cb2 = function()
				local cam, h = Workspace.CurrentCamera, hum(p.Character)
				if cam and h then cam.CameraSubject = h; note("vendo " .. p.Name) else note("player sem personagem") end
			end }
		end
	end
	fillList(plist, entries)
	note(#entries .. " players")
end)
plist = addList(pages.Teleport)
addButton(pages.Teleport, "Parar de ver (camera normal)", function()
	local cam, h = Workspace.CurrentCamera, hum()
	if cam and h then cam.CameraSubject = h end
end)
addHeader(pages.Teleport, "Olhos no mapa")
local elist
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
	fillList(elist, entries)
	note(#entries == 0 and "0 olhos no mapa (ajuste CFG.EyePatterns)" or (#entries .. " olhos; (x) = recusado pelo filtro"))
end)
elist = addList(pages.Teleport)
addHeader(pages.Teleport, "Ponto seguro")
addButton(pages.Teleport, "Definir ponto seguro aqui", function()
	local r = root()
	if r then CFG.SafePoint = r.CFrame; refreshUI(); note("Ponto seguro salvo") end
end)
addButton(pages.Teleport, "Ir ao ponto seguro", function()
	if CFG.SafePoint then tpTo(CFG.SafePoint) else note("defina o ponto seguro primeiro") end
end)
-- Debug
addHeader(pages.Legado, "Esconder e esperar a idade alvo"); togglesFor("Legado")
addInput(pages.Legado, "Metas: itens que voce quer ter (ex.: rinnegan, samehada)", function() return listText(CFG.Goals) end,
	function(t) CFG.Goals = csv(t); refreshUI() end)
addSlider(pages.Legado, "Idade alvo (anos)", 20, 200, function() return CFG.TargetAge end, function(v) CFG.TargetAge = v end)
addSlider(pages.Legado, "Profundidade (studs)", 20, 200, function() return CFG.HideDepth end, function(v) CFG.HideDepth = v end)
addHeader(pages.Legado, "Salvar personagem (so com a sua autorizacao)")
addButton(pages.Legado, "Gravar acao de salvar (faca 1x em 6s)", function() learnSave(6) end)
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
	pcall(autodetect)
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
		"bolsa de olhos: " .. (hasBag() and "tenho" or "nao tenho") .. "  craft: " .. ((CFG.EyeBagCraft or bag.r) and "gravado" or "tentara bancada"),
		"salvar personagem: " .. ((CFG.SaveCharacter or saveAct.r) and "gravado" or "NAO gravado"),
		"vilas: " .. #vs .. "/4", "olhos no mapa: " .. #eyeCandidates(),
		"executor: hook=" .. yn(hookmetamethod) .. " touch=" .. yn(firetouchinterest) .. " prompt=" .. yn(fireproximityprompt)
			.. " click=" .. yn(fireclickdetector) .. " arquivos=" .. yn(writefile) .. " clip=" .. yn(setclipboard),
		"executor2: nome=" .. tostring(identifyexecutor and select(1, identifyexecutor()) or "?") .. " conexoes=" .. yn(getconnections)
			.. " firesignal=" .. yn(firesignal) .. " gethui=" .. yn(gethui) .. " newcclosure=" .. yn(newcclosure)
			.. " teclado/mouse virtual=" .. (pcall(function() return game:GetService("VirtualInputManager").SendKeyEvent end) and "OK" or "-")
			.. " toque=" .. tostring(game:GetService("UserInputService").TouchEnabled) .. " teclado=" .. tostring(game:GetService("UserInputService").KeyboardEnabled),
	}
	local txt = table.concat(L, "\n")
	print("[NC diagnostico]\n" .. txt)
	if setclipboard then pcall(setclipboard, txt) end
	note("Diagnostico no console/clipboard")
end
addSwitch(pages.Combate, "Atacar de baixo da terra (sobe so p/ golpear)", function() return CFG.UndergroundAttack end,
	function(v) CFG.UndergroundAttack = v; if not v and UG.release then UG.release() end end)
addSlider(pages.Combate, "Profundidade embaixo do alvo (studs)", 10, 120, function() return CFG.AttackDepth end, function(v) CFG.AttackDepth = v end)
addSlider(pages.Combate, "Tempo em cima do alvo por golpe (ms)", 50, 300, function() return CFG.SurfaceTime * 1000 end, function(v) CFG.SurfaceTime = v / 1000 end)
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
do   -- diagnostico interno: estado dos modulos, erros, historico, conflitos, desempenho, exportacao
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
	if #Core.errs == 0 then return "nenhum erro registrado" end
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
	if on.god and on.retreat then L[#L + 1] = "vida infinita + fugir/curar: redundante" end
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
function Core.show(txt) box.Text = txt; print("[NC debug]\n" .. txt) end
function Core.export()
	local txt = table.concat({ "== MODULOS ==", Core.modules(), "== ERROS ==", Core.errors(), "== CONFLITOS ==", Core.conflicts(),
		"== DESEMPENHO ==", Core.perfText(), "== HISTORICO ==", Core.history() }, "\n")
	local where = {}
	if setclipboard and pcall(setclipboard, txt) then where[#where + 1] = "area de transferencia" end
	if writefile and pcall(writefile, "NinjaCiv_log.txt", txt) then where[#where + 1] = "NinjaCiv_log.txt" end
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
	for _, t in ipairs(l) do print(string.format("[NC olho] %s rank %d via '%s' a %.0f studs", t.p.Name, t.rank, tostring(t.name), t.dist)) end
	note(#l .. " player(s) com Rinnegan/Mangekyo (console tem detalhes)")
end)
addButton(pages.Debug, "Analisar nomes do mapa (melhor combinacao)", function() analyzeNames(false) end)
addButton(pages.Debug, "Adotar nomes parecidos achados", function() analyzeNames(true) end)
addButton(pages.Debug, "Categoria p/ aprender: " .. learnCatLabel().label, function(b)
	learnCatI += 1; b.Text = "Categoria p/ aprender: " .. learnCatLabel().label
end)
addButton(pages.Debug, "Associar item na mao / mais perto a categoria", learnNear)
addButton(pages.Debug, "Esquecer nomes aprendidos", forgetNames)
addSlider(pages.Debug, "Rigor da comparacao de nomes %", 50, 95, function() return CFG.FuzzyMin * 100 end,
	function(v) CFG.FuzzyMin = v / 100 end)
addButton(pages.Debug, "Remote log: off", function(b)
	setRemoteLog(not logOn); b.Text = "Remote log: " .. (logOn and "ON" or "off")
end)
addButton(pages.Debug, "Auto-detectar idade / familia", autodetect)
pcall(autodetect)
addHeader(pages.Debug, "Utilidades"); togglesFor("Debug")
local function setTheme(name)
	local th = THEMES[name] or THEMES.Doom
	T.accent, T.accent2 = th[1], th[2]
	CFG.Theme = THEMES[name] and name or "Doom"
	for _, a in ipairs(accents) do pcall(function() a.inst[a.prop] = T[a.which] end) end
	for _, fn in ipairs(accentFns) do pcall(fn) end
	setTab(curTab); refreshUI()
end
addButton(pages.Debug, "Tema: " .. tostring(CFG.Theme) .. " (clique p/ trocar)", function(b)
	local idx = 1
	for i, n in ipairs(THEME_ORDER) do if n == CFG.Theme then idx = i end end
	local nxt = THEME_ORDER[idx % #THEME_ORDER + 1]
	setTheme(nxt); b.Text = "Tema: " .. nxt .. " (clique p/ trocar)"
end)
addSlider(pages.Debug, "Escala da interface %", 60, 140, function() return CFG.UIScale * 100 end,
	function(v) CFG.UIScale = v / 100; uiscale.Scale = v / 100 end)
addButton(pages.Debug, "Salvar config", saveCfg)
addButton(pages.Debug, "Carregar config", function() loadCfg(false) end)
local function unload()
	pcall(saveCfg)
	for _, f in ipairs(features) do setFeature(f, false) end
	logOn = false; learning = false; Spawn.on = false; Guide.on = false; CFG.AimOn = false
	pcall(UG.release); Core.lock = {}
	espClear(); nespClear(); iespClear(); eespClear()
	for _, c in ipairs(conns) do c:Disconnect() end
	local cam, h = Workspace.CurrentCamera, hum()
	if cam and h then cam.CameraSubject = h end
	toastFn = nil
	gui:Destroy()
end
local function panic()
	for _, f in ipairs(features) do pcall(setFeature, f, false); f.request_off = false end
	CFG.AimOn = false; Guide.aimStarted = false; CFG.HuntEyes = false; CFG.GuideManual = false
	Guide.on = false; logOn = false; learning = false; Spawn.on = false
	pcall(UG.release); Core.lock = {}; Core.event("PARAR TUDO")
	stealthPaused = false; huntBusy = false; retreatBusy = false
	pcall(espClear); pcall(nespClear); pcall(iespClear); pcall(eespClear)
	local cam, h = Workspace.CurrentCamera, hum()
	if cam and h then cam.CameraSubject = h end
	pcall(refreshUI)
	note("PARADO: todas as funcoes desligadas")
end
addButton(pages.Debug, "PARAR TUDO (desliga todas as funcoes)", panic)
addButton(pages.Debug, "Descarregar tudo (salva a config)", unload)
headBtn("X", -34, T.bad, unload)
headBtn("\226\150\160", -94, Color3.fromRGB(190, 30, 30), panic)
headBtn("-", -64, T.off, function() setOpen(false) end)

pcall(setTab, "Combate")
pcall(refreshUI)
pcall(setTheme, CFG.Theme)
pcall(function()   -- tamanho que cabe na tela (celular tem pouca altura)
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
	pcall(function() doomSplashFrame:FindFirstChildOfClass("TextBox").Text = "DOOM V2 carregado" end)
	task.delay(2.5, function() pcall(function() doomSplash:Destroy() end) end)
else
	local msg = "DOOM V2 ERRO (me mande este texto):\n" .. tostring(__doomErr)
	warn(msg); print(msg)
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
