-- ============================================
-- 🎯 MENU PREMIUM - XENO SCRIPT
-- ============================================

local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")
local RunService = game:GetService("RunService")

local player = Players.LocalPlayer
local mouse = player:GetMouse()

-- ============================================
-- CRIAÇÃO DA GUI PRINCIPAL
-- ============================================

local screenGui = Instance.new("ScreenGui")
screenGui.Name = "XenoPremiumMenu"
screenGui.Parent = player.PlayerGui
screenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling

-- ============================================
-- EFEITO DE FUNDO (BLUR)
-- ============================================

local background = Instance.new("Frame")
background.Size = UDim2.new(1, 0, 1, 0)
background.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
background.BackgroundTransparency = 0.5
background.Parent = screenGui

-- ============================================
-- MENU PRINCIPAL
-- ============================================

local menu = Instance.new("Frame")
menu.Size = UDim2.new(0, 450, 0, 600)
menu.Position = UDim2.new(0.5, -225, 0.5, -300)
menu.BackgroundColor3 = Color3.fromRGB(20, 22, 30)
menu.BackgroundTransparency = 0.1
menu.BorderSizePixel = 0
menu.Parent = screenGui

-- Cantos arredondados
local corner = Instance.new("UICorner")
corner.CornerRadius = UDim.new(0, 16)
corner.Parent = menu

-- Borda com brilho
local stroke = Instance.new("UIStroke")
stroke.Color = Color3.fromRGB(100, 120, 255)
stroke.Thickness = 1.5
stroke.Transparency = 0.6
stroke.Parent = menu

-- Sombra (backdrop)
local shadow = Instance.new("Frame")
shadow.Size = UDim2.new(1, 20, 1, 20)
shadow.Position = UDim2.new(0, -10, 0, -10)
shadow.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
shadow.BackgroundTransparency = 0.6
shadow.BorderSizePixel = 0
shadow.Parent = menu

local shadowCorner = Instance.new("UICorner")
shadowCorner.CornerRadius = UDim.new(0, 20)
shadowCorner.Parent = shadow

-- ============================================
-- TOPO DO MENU (TÍTULO + CONTROLES)
-- ============================================

local topBar = Instance.new("Frame")
topBar.Size = UDim2.new(1, 0, 0, 60)
topBar.BackgroundColor3 = Color3.fromRGB(30, 35, 50)
topBar.BackgroundTransparency = 0.8
topBar.BorderSizePixel = 0
topBar.Parent = menu

local topCorner = Instance.new("UICorner")
topCorner.CornerRadius = UDim.new(0, 16)
topCorner.Parent = topBar

local title = Instance.new("TextLabel")
title.Size = UDim2.new(0.7, 0, 1, 0)
title.Position = UDim2.new(0.05, 0, 0, 0)
title.BackgroundTransparency = 1
title.Text = "⚡ XENO PREMIUM"
title.TextColor3 = Color3.fromRGB(255, 255, 255)
title.TextSize = 22
title.TextXAlignment = Enum.TextXAlignment.Left
title.Font = Enum.Font.GothamBold
title.Parent = topBar

local subTitle = Instance.new("TextLabel")
subTitle.Size = UDim2.new(0.7, 0, 1, 0)
subTitle.Position = UDim2.new(0.05, 0, 0.5, 0)
subTitle.BackgroundTransparency = 1
subTitle.Text = "v2.0 | Universal"
subTitle.TextColor3 = Color3.fromRGB(150, 160, 200)
subTitle.TextSize = 12
subTitle.TextXAlignment = Enum.TextXAlignment.Left
subTitle.Font = Enum.Font.Gotham
subTitle.Parent = topBar

-- Botão Fechar
local closeBtn = Instance.new("TextButton")
closeBtn.Size = UDim2.new(0, 40, 0, 40)
closeBtn.Position = UDim2.new(1, -50, 0, 10)
closeBtn.BackgroundColor3 = Color3.fromRGB(200, 50, 50)
closeBtn.BackgroundTransparency = 0.8
closeBtn.Text = "✕"
closeBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
closeBtn.TextSize = 20
closeBtn.Font = Enum.Font.GothamBold
closeBtn.BorderSizePixel = 0
closeBtn.Parent = topBar

local closeCorner = Instance.new("UICorner")
closeCorner.CornerRadius = UDim.new(0, 8)
closeCorner.Parent = closeBtn

closeBtn.MouseButton1Click:Connect(function()
    screenGui:Destroy()
end)

-- Botão Minimizar
local minBtn = Instance.new("TextButton")
minBtn.Size = UDim2.new(0, 40, 0, 40)
minBtn.Position = UDim2.new(1, -95, 0, 10)
minBtn.BackgroundColor3 = Color3.fromRGB(50, 50, 80)
minBtn.BackgroundTransparency = 0.8
minBtn.Text = "─"
minBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
minBtn.TextSize = 20
minBtn.Font = Enum.Font.GothamBold
minBtn.BorderSizePixel = 0
minBtn.Parent = topBar

local minCorner = Instance.new("UICorner")
minCorner.CornerRadius = UDim.new(0, 8)
minCorner.Parent = minBtn

local menuVisivel = true
minBtn.MouseButton1Click:Connect(function()
    menuVisivel = not menuVisivel
    menu.Visible = menuVisivel
end)

-- ============================================
-- SISTEMA DE ABAS
-- ============================================

local tabContainer = Instance.new("Frame")
tabContainer.Size = UDim2.new(1, 0, 0, 45)
tabContainer.Position = UDim2.new(0, 0, 0, 60)
tabContainer.BackgroundColor3 = Color3.fromRGB(25, 28, 40)
tabContainer.BackgroundTransparency = 0.5
tabContainer.BorderSizePixel = 0
tabContainer.Parent = menu

local tabs = {"🎯 Aimbot", "👁️ ESP", "🎨 Visuals", "⚙️ Settings"}
local tabButtons = {}
local tabPages = {}

local currentTab = 1

for i, tabName in ipairs(tabs) do
    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(0.25, 0, 1, 0)
    btn.Position = UDim2.new((i-1) * 0.25, 0, 0, 0)
    btn.BackgroundColor3 = Color3.fromRGB(30, 35, 50)
    btn.BackgroundTransparency = 0.5
    btn.Text = tabName
    btn.TextColor3 = Color3.fromRGB(180, 190, 220)
    btn.TextSize = 13
    btn.Font = Enum.Font.GothamSemibold
    btn.BorderSizePixel = 0
    btn.Parent = tabContainer
    
    if i == 1 then
        btn.BackgroundColor3 = Color3.fromRGB(60, 80, 200)
        btn.BackgroundTransparency = 0.3
        btn.TextColor3 = Color3.fromRGB(255, 255, 255)
    end
    
    tabButtons[i] = btn
    
    -- Página da aba
    local page = Instance.new("Frame")
    page.Size = UDim2.new(1, 0, 1, -105)
    page.Position = UDim2.new(0, 0, 0, 105)
    page.BackgroundTransparency = 1
    page.Parent = menu
    page.Visible = (i == 1)
    tabPages[i] = page
    
    btn.MouseButton1Click:Connect(function()
        for j, btn2 in ipairs(tabButtons) do
            btn2.BackgroundColor3 = Color3.fromRGB(30, 35, 50)
            btn2.BackgroundTransparency = 0.5
            btn2.TextColor3 = Color3.fromRGB(180, 190, 220)
            tabPages[j].Visible = false
        end
        btn.BackgroundColor3 = Color3.fromRGB(60, 80, 200)
        btn.BackgroundTransparency = 0.3
        btn.TextColor3 = Color3.fromRGB(255, 255, 255)
        tabPages[i].Visible = true
        currentTab = i
    end)
end

-- ============================================
-- FUNÇÃO PARA CRIAR BOTÕES TOGGLE
-- ============================================

local function createToggle(parent, yPos, label, defaultState)
    local toggleFrame = Instance.new("Frame")
    toggleFrame.Size = UDim2.new(0.9, 0, 0, 40)
    toggleFrame.Position = UDim2.new(0.05, 0, 0, yPos)
    toggleFrame.BackgroundColor3 = Color3.fromRGB(35, 40, 55)
    toggleFrame.BackgroundTransparency = 0.5
    toggleFrame.BorderSizePixel = 0
    toggleFrame.Parent = parent
    
    local corner = Instance.new("UICorner")
    corner.CornerRadius = UDim.new(0, 8)
    corner.Parent = toggleFrame
    
    local text = Instance.new("TextLabel")
    text.Size = UDim2.new(0.7, 0, 1, 0)
    text.Position = UDim2.new(0.05, 0, 0, 0)
    text.BackgroundTransparency = 1
    text.Text = label
    text.TextColor3 = Color3.fromRGB(200, 210, 240)
    text.TextSize = 14
    text.TextXAlignment = Enum.TextXAlignment.Left
    text.Font = Enum.Font.Gotham
    text.Parent = toggleFrame
    
    local toggleBtn = Instance.new("TextButton")
    toggleBtn.Size = UDim2.new(0, 50, 0, 26)
    toggleBtn.Position = UDim2.new(0.85, 0, 0.5, -13)
    toggleBtn.BackgroundColor3 = Color3.fromRGB(200, 50, 50)
    toggleBtn.BackgroundTransparency = 0.3
    toggleBtn.Text = ""
    toggleBtn.BorderSizePixel = 0
    toggleBtn.Parent = toggleFrame
    
    local toggleCorner = Instance.new("UICorner")
    toggleCorner.CornerRadius = UDim.new(1, 0)
    toggleCorner.Parent = toggleBtn
    
    -- Bola do toggle
    local ball = Instance.new("Frame")
    ball.Size = UDim2.new(0, 20, 0, 20)
    ball.Position = UDim2.new(0, 3, 0.5, -10)
    ball.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
    ball.BackgroundTransparency = 0.2
    ball.BorderSizePixel = 0
    ball.Parent = toggleBtn
    
    local ballCorner = Instance.new("UICorner")
    ballCorner.CornerRadius = UDim.new(1, 0)
    ballCorner.Parent = ball
    
    local state = defaultState or false
    
    local function updateToggle()
        if state then
            toggleBtn.BackgroundColor3 = Color3.fromRGB(50, 200, 80)
            toggleBtn.BackgroundTransparency = 0.3
            ball.Position = UDim2.new(0, 27, 0.5, -10)
        else
            toggleBtn.BackgroundColor3 = Color3.fromRGB(200, 50, 50)
            toggleBtn.BackgroundTransparency = 0.3
            ball.Position = UDim2.new(0, 3, 0.5, -10)
        end
    end
    updateToggle()
    
    toggleBtn.MouseButton1Click:Connect(function()
        state = not state
        updateToggle()
        return state
    end)
    
    return toggleFrame, function() return state end, function(newState)
        state = newState
        updateToggle()
    end
end

-- ============================================
-- FUNÇÃO PARA CRIAR SLIDER
-- ============================================

local function createSlider(parent, yPos, label, min, max, default)
    local sliderFrame = Instance.new("Frame")
    sliderFrame.Size = UDim2.new(0.9, 0, 0, 50)
    sliderFrame.Position = UDim2.new(0.05, 0, 0, yPos)
    sliderFrame.BackgroundColor3 = Color3.fromRGB(35, 40, 55)
    sliderFrame.BackgroundTransparency = 0.5
    sliderFrame.BorderSizePixel = 0
    sliderFrame.Parent = parent
    
    local corner = Instance.new("UICorner")
    corner.CornerRadius = UDim.new(0, 8)
    corner.Parent = sliderFrame
    
    local text = Instance.new("TextLabel")
    text.Size = UDim2.new(0.5, 0, 0.5, 0)
    text.Position = UDim2.new(0.05, 0, 0, 0)
    text.BackgroundTransparency = 1
    text.Text = label
    text.TextColor3 = Color3.fromRGB(200, 210, 240)
    text.TextSize = 14
    text.TextXAlignment = Enum.TextXAlignment.Left
    text.Font = Enum.Font.Gotham
    text.Parent = sliderFrame
    
    local valueLabel = Instance.new("TextLabel")
    valueLabel.Size = UDim2.new(0.2, 0, 0.5, 0)
    valueLabel.Position = UDim2.new(0.75, 0, 0, 0)
    valueLabel.BackgroundTransparency = 1
    valueLabel.Text = tostring(default)
    valueLabel.TextColor3 = Color3.fromRGB(100, 200, 255)
    valueLabel.TextSize = 14
    valueLabel.TextXAlignment = Enum.TextXAlignment.Right
    valueLabel.Font = Enum.Font.GothamBold
    valueLabel.Parent = sliderFrame
    
    local slider = Instance.new("Frame")
    slider.Size = UDim2.new(0.9, 0, 0, 4)
    slider.Position = UDim2.new(0.05, 0, 0.75, 0)
    slider.BackgroundColor3 = Color3.fromRGB(50, 55, 70)
    slider.BackgroundTransparency = 0.5
    slider.BorderSizePixel = 0
    slider.Parent = sliderFrame
    
    local sliderCorner = Instance.new("UICorner")
    sliderCorner.CornerRadius = UDim.new(1, 0)
    sliderCorner.Parent = slider
    
    local fill = Instance.new("Frame")
    fill.Size = UDim2.new((default - min) / (max - min), 0, 1, 0)
    fill.BackgroundColor3 = Color3.fromRGB(60, 100, 255)
    fill.BorderSizePixel = 0
    fill.Parent = slider
    
    local fillCorner = Instance.new("UICorner")
    fillCorner.CornerRadius = UDim.new(1, 0)
    fillCorner.Parent = fill
    
    local value = default or 0
    local dragging = false
    
    local function updateSlider(mouseX)
        local relX = math.clamp((mouseX - slider.AbsolutePosition.X) / slider.AbsoluteSize.X, 0, 1)
        value = min + (max - min) * relX
        value = math.round(value)
        fill.Size = UDim2.new(relX, 0, 1, 0)
        valueLabel.Text = tostring(value)
    end
    
    slider.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 then
            dragging = true
            updateSlider(input.Position.X)
        end
    end)
    
    UserInputService.InputChanged:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseMovement and dragging then
            updateSlider(input.Position.X)
        end
    end)
    
    UserInputService.InputEnded:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 then
            dragging = false
        end
    end)
    
    return sliderFrame, function() return value end, function(newValue)
        value = math.clamp(newValue, min, max)
        local relX = (value - min) / (max - min)
        fill.Size = UDim2.new(relX, 0, 1, 0)
        valueLabel.Text = tostring(value)
    end
end

-- ============================================
-- FUNÇÃO PARA CRIAR DROPDOWN
-- ============================================

local function createDropdown(parent, yPos, label, options)
    local dropdownFrame = Instance.new("Frame")
    dropdownFrame.Size = UDim2.new(0.9, 0, 0, 40)
    dropdownFrame.Position = UDim2.new(0.05, 0, 0, yPos)
    dropdownFrame.BackgroundColor3 = Color3.fromRGB(35, 40, 55)
    dropdownFrame.BackgroundTransparency = 0.5
    dropdownFrame.BorderSizePixel = 0
    dropdownFrame.Parent = parent
    
    local corner = Instance.new("UICorner")
    corner.CornerRadius = UDim.new(0, 8)
    corner.Parent = dropdownFrame
    
    local text = Instance.new("TextLabel")
    text.Size = UDim2.new(0.4, 0, 1, 0)
    text.Position = UDim2.new(0.05, 0, 0, 0)
    text.BackgroundTransparency = 1
    text.Text = label
    text.TextColor3 = Color3.fromRGB(200, 210, 240)
    text.TextSize = 14
    text.TextXAlignment = Enum.TextXAlignment.Left
    text.Font = Enum.Font.Gotham
    text.Parent = dropdownFrame
    
    local selected = Instance.new("TextLabel")
    selected.Size = UDim2.new(0.4, 0, 1, 0)
    selected.Position = UDim2.new(0.55, 0, 0, 0)
    selected.BackgroundTransparency = 1
    selected.Text = options[1] or ""
    selected.TextColor3 = Color3.fromRGB(100, 200, 255)
    selected.TextSize = 14
    selected.TextXAlignment = Enum.TextXAlignment.Right
    selected.Font = Enum.Font.GothamBold
    selected.Parent = dropdownFrame
    
    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(1, 0, 1, 0)
    btn.BackgroundTransparency = 1
    btn.Text = ""
    btn.Parent = dropdownFrame
    
    local currentOption = 1
    
    btn.MouseButton1Click:Connect(function()
        currentOption = currentOption % #options + 1
        selected.Text = options[currentOption]
    end)
    
    return dropdownFrame, function() return options[currentOption] end
end

-- ============================================
-- ABA 1: AIMBOT
-- ============================================

local aimbotPage = tabPages[1]

local toggle1, getState1 = createToggle(aimbotPage, 10, "🔫 Aimbot Ativo", true)
local toggle2, getState2 = createToggle(aimbotPage, 60, "🎯 Mira na Cabeça", true)
local toggle3, getState3 = createToggle(aimbotPage, 110, "🔄 Mira Suave (Smooth)", false)
local slider1, getSlider1 = createSlider(aimbotPage, 170, "🎚️ Suavidade", 1, 20, 10)
local slider2, getSlider2 = createSlider(aimbotPage, 230, "📐 FOV (Campo de Visão)", 30, 360, 120)
local dropdown1, getDrop1 = createDropdown(aimbotPage, 290, "🔍 Prioridade", {"Distância", "Vida", "Nome"})

-- ============================================
-- ABA 2: ESP
-- ============================================

local espPage = tabPages[2]

local toggle4, getState4 = createToggle(espPage, 10, "👁️ ESP Ativo", false)
local toggle5, getState5 = createToggle(espPage, 60, "📦 ESP Box (caixa)", false)
local toggle6, getState6 = createToggle(espPage, 110, "🔴 ESP Skeleton (ossos)", false)
local toggle7, getState7 = createToggle(espPage, 160, "🏷️ ESP Nomes", true)
local dropdown2, getDrop2 = createDropdown(espPage, 220, "🎨 Cor ESP", {"Vermelho", "Azul", "Verde", "Amarelo", "Roxo"})

-- ============================================
-- ABA 3: VISUALS
-- ============================================

local visualPage = tabPages[3]

local toggle8, getState8 = createToggle(visualPage, 10, "🌞 Full Bright (luz total)", false)
local toggle9, getState9 = createToggle(visualPage, 60, "🔄 Chams (cores nos jogadores)", false)
local toggle10, getState10 = createToggle(visualPage, 110, "🔦 Wallhack (ver através de paredes)", false)
local slider3, getSlider3 = createSlider(visualPage, 170, "🔆 Brilho", 0, 100, 50)

-- ============================================
-- ABA 4: SETTINGS
-- ============================================

local settingsPage = tabPages[4]

local toggle11, getState11 = createToggle(settingsPage, 10, "⌨️ Atalho do Menu (F2)", true)
local toggle12, getState12 = createToggle(settingsPage, 60, "🔒 Anti-Ban (proteção)", false)
local toggle13, getState13 = createToggle(settingsPage, 110, "📊 Mostrar FPS", true)

local keyLabel = Instance.new("TextLabel")
keyLabel.Size = UDim2.new(0.9, 0, 0, 30)
keyLabel.Position = UDim2.new(0.05, 0, 0.45, 0)
keyLabel.BackgroundTransparency = 1
keyLabel.Text = "🟢 Status: Conectado ao Xeno"
keyLabel.TextColor3 = Color3.fromRGB(100, 255, 100)
keyLabel.TextSize = 14
keyLabel.Font = Enum.Font.Gotham
keyLabel.Parent = settingsPage

-- ============================================
-- DRAG DO MENU (arrastar)
-- ============================================

local dragging = false
local dragStart, startPos

topBar.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 then
        dragging = true
        dragStart = input.Position
        startPos = menu.Position
    end
end)

UserInputService.InputChanged:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseMovement and dragging then
        local delta = input.Position - dragStart
        menu.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
    end
end)

UserInputService.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 then
        dragging = false
    end
end)

-- ============================================
-- ATALHO DO TECLADO (F2 pra abrir/fechar)
-- ============================================

UserInputService.InputBegan:Connect(function(input, gameProcessed)
    if gameProcessed then return end
    if input.KeyCode == Enum.KeyCode.F2 then
        menu.Visible = not menu.Visible
    end
end)

-- ============================================
-- STATUS E INFORMAÇÕES
-- ============================================

print("✅ MENU PREMIUM CARREGADO COM SUCESSO!")
print("📌 Aperte F2 para abrir/fechar o menu")
print("🎯 Divirta-se!")

-- ============================================
-- FUNÇÃO PARA PEGAR TODOS OS VALORES (EXEMPLO)
-- ============================================

function getMenuValues()
    return {
        aimbot = getState1(),
        headshot = getState2(),
        smooth = getState3(),
        smoothness = getSlider1(),
        fov = getSlider2(),
        priority = getDrop1(),
        esp = getState4(),
        espBox = getState5(),
        espSkeleton = getState6(),
        espName = getState7(),
        espColor = getDrop2(),
        fullBright = getState8(),
        chams = getState9(),
        wallhack = getState10(),
        brightness = getSlider3(),
        keyBind = getState11(),
        antiBan = getState12(),
        fps = getState13()
    }
end

-- ============================================
-- PRINT DOS VALORES A CADA 5 SEG (DEBUG)
-- ============================================

spawn(function()
    while wait(5) do
        local values = getMenuValues()
        -- print("🎯 Valores atuais:", values)
    end
end)
