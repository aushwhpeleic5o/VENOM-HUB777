--==================================================================
--  VENOM HUB  ·  loader con key system + rebrand de Kevin/Keven Hub
--==================================================================
local CONFIG = {
    URL          = "https://is.gd/N9X2TZ",
    KEY          = "venom hub",         -- key (se compara en minúsculas)
    GUARDAR_KEY  = true,                -- recuerda la key en el dispositivo
    ARCHIVO_KEY  = "venomhub_key.txt",
    VIGILAR_MS   = 240000,              -- tiempo que vigila la UI (4 min)
    WA_VIEJO     = "https://whatsapp.com/channel/0029VbDtmDY2v1Is2rppES40",
    WA_NUEVO     = "https://whatsapp.com/channel/0029Vb9fgMaA89MfPPnKiS0p",
}

local function limpio(s)
    return (tostring(s):gsub("^%s+", ""):gsub("%s+$", ""):lower())
end

local function get(u)
    return game:HttpGet(u, true)
end

--================================================= parcheo de WhatsApp
local function instalarParcheWhatsApp()
    local function corregirTexto(val)
        if type(val) ~= "string" then return val end
        if val:find("0029VbDtmDY2v1Is2rppES40", 1, true) then
            val = val:gsub("https://whatsapp%.com/channel/0029VbDtmDY2v1Is2rppES40", CONFIG.WA_NUEVO)
            val = val:gsub("0029VbDtmDY2v1Is2rppES40", "0029Vb9fgMaA89MfPPnKiS0p")
        end
        return val
    end

    local origSet = rawget(_G, "setclipboard") or (type(setclipboard) == "function" and setclipboard)
    if type(origSet) == "function" then
        local envuelto = function(texto, ...)
            return origSet(corregirTexto(texto), ...)
        end
        pcall(function() setclipboard = envuelto end)
        pcall(function() rawset(_G, "setclipboard", envuelto) end)
        pcall(function() if getgenv then getgenv().setclipboard = envuelto end end)
    end

    local origTo = rawget(_G, "toclipboard") or (type(toclipboard) == "function" and toclipboard)
    if type(origTo) == "function" then
        local envueltoTo = function(texto, ...)
            return origTo(corregirTexto(texto), ...)
        end
        pcall(function() toclipboard = envueltoTo end)
        pcall(function() rawset(_G, "toclipboard", envueltoTo) end)
        pcall(function() if getgenv then getgenv().toclipboard = envueltoTo end end)
    end
end

--================================================= descarga del script
local function descargar()
    local ok, res = pcall(get, CONFIG.URL)
    if ok and res and #res > 40 and not res:find("has been shortened", 1, true) then
        return res
    end
    local ok2, stats = pcall(get, CONFIG.URL .. "+")
    if ok2 and stats then
        local destino = stats:match('Target:%s*<a[^>]-href="([^"]+)"')
            or stats:match('Target:%s*(https?://[^%s"<]+)')
            or stats:match('id="target"[^>]-href="([^"]+)"')
        if destino then
            local ok3, real = pcall(get, destino)
            if ok3 and real and #real > 40 then return real end
        end
    end
    return nil
end

--================================================= rebrand sobre el código
local VARIANTES = {
    { "Kevin Hub", "Venom Hub" }, { "KEVEN HUB", "VENOM HUB" }, { "Keven Hub", "Venom Hub" },
    { "keven hub", "venom hub" }, { "kevin hub", "venom hub" }, { "KEVIN HUB", "VENOM HUB" },
    { "KevinHub",  "VenomHub"  }, { "KevenHub",  "VenomHub"  },
    { "KEVENHUB",  "VENOMHUB"  }, { "kevenhub",  "venomhub"  }, { "kevinhub",  "venomhub"  },
    { "Kevin",     "Venom"     }, { "Keven",     "Venom"     },
    { "KEVIN",     "VENOM"     }, { "KEVEN",     "VENOM"     },
    { CONFIG.WA_VIEJO, CONFIG.WA_NUEVO },
    { "0029VbDtmDY2v1Is2rppES40", "0029Vb9fgMaA89MfPPnKiS0p" },
}

local function rebrand(fuente)
    local total = 0
    for _, par in ipairs(VARIANTES) do
        local patron = par[1]:gsub("%p", "%%%0")
        local n
        fuente, n = fuente:gsub(patron, par[2])
        total = total + n
    end
    return fuente, total
end

--================================================= rebrand en runtime (UI)
local function arreglarInstancia(inst)
    pcall(function()
        if inst:IsA("TextLabel") or inst:IsA("TextButton") or inst:IsA("TextBox") then
            local t = inst.Text
            if t and t ~= "" then
                local novo = t:gsub("[Kk][Ee][Vv][Ee][Nn]%s*[Hh][Uu][Bb]", "Venom Hub")
                novo = novo:gsub("[Kk][Ee][Vv][Ii][Nn]%s*[Hh][Uu][Bb]", "Venom Hub")
                novo = novo:gsub("[Kk][Ee][Vv][Ee][Nn]", "Venom")
                novo = novo:gsub("[Kk][Ee][Vv][Ii][Nn]", "Venom")
                if novo ~= t then inst.Text = novo end
            end
            local ph = inst.PlaceholderText
            if ph and ph ~= "" then
                local np = ph:gsub("[Kk][Ee][Vv][Ee][Nn]", "Venom"):gsub("[Kk][Ee][Vv][Ii][Nn]", "Venom")
                if np ~= ph then inst.PlaceholderText = np end
            end
        end
        local nm = inst.Name
        if nm and (nm:lower():find("keven", 1, true) or nm:lower():find("kevin", 1, true)) then
            inst.Name = nm:gsub("[Kk][Ee][Vv][Ee][Nn]", "Venom"):gsub("[Kk][Ee][Vv][Ii][Nn]", "Venom")
        end
    end)
end

local function vigilarUI()
    local raices = {}
    local ok, cg = pcall(function() return game:GetService("CoreGui") end)
    if ok and cg then table.insert(raices, cg) end
    pcall(function() table.insert(raices, game.Players.LocalPlayer.PlayerGui) end)

    local conexiones = {}
    local vivo = true

    for _, raiz in ipairs(raices) do
        pcall(function()
            for _, d in ipairs(raiz:GetDescendants()) do arreglarInstancia(d) end
            table.insert(conexiones, raiz.DescendantAdded:Connect(arreglarInstancia))
        end)
    end

    task.delay(CONFIG.VIGILAR_MS / 1000, function()
        vivo = false
        for _, c in ipairs(conexiones) do pcall(function() c:Disconnect() end) end
    end)
    return function() return vivo end
end

--================================================= arranque
local function arrancar()
    instalarParcheWhatsApp()

    local fuente = descargar()
    if not fuente then
        warn("[Venom Hub] No pude descargar el script. El enlace puede estar muerto.")
        return
    end

    local parcheado, n = rebrand(fuente)
    print(("[Venom Hub] Descargado: %d chars · reemplazos en código: %d"):format(#fuente, n))
    if n == 0 then
        print("[Venom Hub] Sin coincidencias en el texto (ofuscado). El rebrand se hará en la interfaz.")
    end

    vigilarUI()

    local fn, err = loadstring(parcheado)
    if not fn then
        warn("[Venom Hub] Error de sintaxis: " .. tostring(err))
        return
    end
    local ok, err2 = pcall(fn)
    if not ok then warn("[Venom Hub] Error al ejecutar: " .. tostring(err2)) end
end

--================================================= key system
local function pedirKey(alPasar)
    local gui = Instance.new("ScreenGui")
    gui.Name = "VenomHub_Key"
    gui.ResetOnSpawn = false
    gui.IgnoreGuiInset = true
    pcall(function() gui.Parent = game:GetService("CoreGui") end)
    if not gui.Parent then gui.Parent = game.Players.LocalPlayer:WaitForChild("PlayerGui") end

    local fondo = Instance.new("Frame")
    fondo.Size = UDim2.fromOffset(320, 190)
    fondo.Position = UDim2.fromScale(0.5, 0.5)
    fondo.AnchorPoint = Vector2.new(0.5, 0.5)
    fondo.BackgroundColor3 = Color3.fromRGB(14, 14, 20)
    fondo.BorderSizePixel = 0
    fondo.Active = true
    fondo.Draggable = true
    fondo.Parent = gui

    local borde = Instance.new("UIStroke")
    borde.Color = Color3.fromRGB(90, 40, 160)
    borde.Thickness = 1.5
    borde.Parent = fondo

    local titulo = Instance.new("TextLabel")
    titulo.Size = UDim2.new(1, -32, 0, 34)
    titulo.Position = UDim2.fromOffset(16, 14)
    titulo.BackgroundTransparency = 1
    titulo.TextColor3 = Color3.fromRGB(190, 140, 255)
    titulo.Font = Enum.Font.GothamBlack
    titulo.TextSize = 20
    titulo.TextXAlignment = Enum.TextXAlignment.Left
    titulo.Text = "VENOM HUB"
    titulo.Parent = fondo

    local sub = Instance.new("TextLabel")
    sub.Size = UDim2.new(1, -32, 0, 18)
    sub.Position = UDim2.fromOffset(16, 46)
    sub.BackgroundTransparency = 1
    sub.TextColor3 = Color3.fromRGB(140, 140, 160)
    sub.Font = Enum.Font.Gotham
    sub.TextSize = 12
    sub.TextXAlignment = Enum.TextXAlignment.Left
    sub.Text = "Introduce la key para continuar"
    sub.Parent = fondo

    local caja = Instance.new("TextBox")
    caja.Size = UDim2.new(1, -32, 0, 36)
    caja.Position = UDim2.fromOffset(16, 76)
    caja.BackgroundColor3 = Color3.fromRGB(24, 24, 34)
    caja.BorderSizePixel = 0
    caja.TextColor3 = Color3.fromRGB(235, 235, 245)
    caja.PlaceholderText = "VENOM HUB"
    caja.PlaceholderColor3 = Color3.fromRGB(100, 100, 120)
    caja.Font = Enum.Font.GothamMedium
    caja.TextSize = 14
    caja.ClearTextOnFocus = false
    caja.Text = ""
    caja.Parent = fondo

    local boton = Instance.new("TextButton")
    boton.Size = UDim2.new(1, -32, 0, 36)
    boton.Position = UDim2.fromOffset(16, 122)
    boton.BackgroundColor3 = Color3.fromRGB(90, 40, 160)
    boton.BorderSizePixel = 0
    boton.TextColor3 = Color3.new(1, 1, 1)
    boton.Font = Enum.Font.GothamBold
    boton.TextSize = 14
    boton.Text = "Verificar"
    boton.Parent = fondo

    local aviso = Instance.new("TextLabel")
    aviso.Size = UDim2.new(1, -32, 0, 16)
    aviso.Position = UDim2.fromOffset(16, 164)
    aviso.BackgroundTransparency = 1
    aviso.TextColor3 = Color3.fromRGB(240, 90, 90)
    aviso.Font = Enum.Font.Gotham
    aviso.TextSize = 12
    aviso.TextXAlignment = Enum.TextXAlignment.Left
    aviso.Text = ""
    aviso.Parent = fondo

    local intentos = 0

    local function verificar()
        local escrita = limpio(caja.Text)
        if escrita == CONFIG.KEY then
            if CONFIG.GUARDAR_KEY then pcall(writefile, CONFIG.ARCHIVO_KEY, CONFIG.KEY) end
            gui:Destroy()
            alPasar()
            return
        end
        intentos = intentos + 1
        aviso.Text = if intentos >= 3 then "Key incorrecta (3 intentos) · la key es: VENOM HUB" else "Key incorrecta"
        caja.Text = ""
    end

    boton.MouseButton1Click:Connect(verificar)
    caja.FocusLost:Connect(function(enter) if enter then verificar() end end)
end

--================================================= entrada
local guardada
if CONFIG.GUARDAR_KEY then pcall(function() guardada = readfile(CONFIG.ARCHIVO_KEY) end) end

if guardada and limpio(guardada) == CONFIG.KEY then
    print("[Venom Hub] Key guardada válida, arrancando...")
    arrancar()
else
    pedirKey(arrancar)
end
