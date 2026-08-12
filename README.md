-- ============================================
-- ❄️ WINTER BETA MENU
-- ============================================

local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")
local RunService = game:GetService("RunService")

local player = Players.LocalPlayer

-- ============================================
-- GUI PRINCIPAL
-- ============================================

local screenGui = Instance.new("ScreenGui")
screenGui.Name = "WinterBeta"
screenGui.Parent = player.PlayerGui
screenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling

-- Fundo escuro (semi-transparente)
local bg = Instance.new("Frame")
bg.Size = UDim2.new(1, 0, 1, 0)
bg.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
bg.BackgroundTransparency = 0.6
bg.Parent = screenGui

-- ============================================
-- MENU PRINCIPAL
-- ============================================

local menu = Instance.new("Frame")
menu.Size = UDim2.new(0, 500, 0, 650)
menu.Position = UDim2.new(0.5, -250, 0.5, -325)
menu.BackgroundColor3 = Color3.fromRGB(20, 22, 30)
menu.BackgroundTransparency = 0.05
menu.BorderSizePixel = 1
menu.BorderColor3 = Color3.fromRGB(80, 200, 255)
menu.Parent = screenGui

-- Cantos arredondados
local corner = Instance.new("UICorner")
corner.CornerRadius = UDim.new(0, 8)
corner.Parent = menu

-- ============================================
-- TOPO - WINTER BETA
-- ============================================

local topBar = Instance.new("Frame")
topBar.Size = UDim2.new(1, 0, 0, 45)
topBar.BackgroundColor3 = Color3.fromRGB(15, 18, 25)
topBar.BackgroundTransparency = 0.3
topBar.BorderSizePixel = 0
topBar.Parent = menu

local title = Instance.new("TextLabel")
title.Size = UDim2.new(0.6, 0, 1, 0)
title.Position = UDim2.new(0.02, 0, 0, 0)
title.BackgroundTransparency = 1
title.Text = "❄️ WINTER BETA"
title.TextColor3 = Color3.fromRGB(80, 200, 255)
title.TextSize = 22
title.TextXAlignment = Enum.TextXAlignment.Left
title.Font = Enum.Font.GothamBold
title.Parent = topBar

local version = Instance.new("TextLabel")
version.Size = UDim2.new(0.2, 0, 1, 0)
version.Position = UDim2.new(0.75, 0, 0, 0)
version.BackgroundTransparency = 1
version.Text = "v1.0"
version.TextColor3 = Color3.fromRGB(100, 100, 120)
version.TextSize = 12
version.TextXAlignment = Enum.TextXAlignment.Right
version.Font = Enum.Font.Gotham
version.Parent = topBar

-- Botão Fechar
local closeBtn = Instance.new("TextButton")
closeBtn.Size = UDim2.new(0, 35, 0, 35)
closeBtn.Position = UDim2.new(1, -40, 0, 5)
closeBtn.BackgroundColor3 = Color3.fromRGB(200, 40, 40)
closeBtn.BackgroundTransparency = 0.7
closeBtn.Text = "✕"
closeBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
closeBtn.TextSize = 16
closeBtn.Font = Enum.Font.GothamBold
closeBtn.BorderSizePixel = 0
closeBtn.Parent = topBar

local closeCorner = Instance.new("UICorner")
closeCorner.CornerRadius = UDim.new(0, 4)
closeCorner.Parent = closeBtn

closeBtn.MouseButton1Click:Connect(function()
    screenGui:Destroy()
end)

-- ============================================
-- FUNÇÃO CHECKBOX (estilo WINTER)
-- ============================================

local function createCheckbox(parent, yPos, label, defaultState, sectionColor)
    local frame = Instance.new("Frame")
    frame.Size = UDim2.new(1, 0, 0, 28)
    frame.Position = UDim2.new(0, 0, 0, yPos)
    frame.BackgroundTransparency = 1
    frame.Parent = parent
    
    local checkbox = Instance.new("TextButton")
    checkbox.Size = UDim2.new(0, 16, 0, 16)
    checkbox.Position = UDim2.new(0.02, 0, 0.5, -8)
    checkbox.BackgroundColor3 = Color3.fromRGB(30, 35, 50)
    checkbox.BackgroundTransparency = 0.3
    checkbox.Text = ""
    checkbox.BorderSizePixel = 1
    checkbox.BorderColor3 = Color3.fromRGB(80, 200, 255)
    checkbox.Parent = frame
    
    local checkCorner = Instance.new("UICorner")
    checkCorner.CornerRadius = UDim.new(0, 3)
    checkCorner.Parent = checkbox
    
    -- Checkmark
    local checkMark = Instance.new("TextLabel")
    checkMark.Size = UDim2.new(1, 0, 1, 0)
    checkMark.BackgroundTransparency = 1
    checkMark.Text = "✓"
    checkMark.TextColor3 = Color3.fromRGB(80, 200, 255)
    checkMark.TextSize = 14
    checkMark.Font = Enum.Font.GothamBold
    checkMark.Visible = defaultState or false
    checkMark.Parent = checkbox
    
    local text = Instance.new("TextLabel")
    text.Size = UDim2.new(0.85, 0, 1, 0)
    text.Position = UDim2.new(0.08, 0, 0, 0)
    text.BackgroundTransparency = 1
    text.Text = label
    text.TextColor3 = Color3.fromRGB(200, 210, 230)
    text.TextSize = 13
    text.TextXAlignment = Enum.TextXAlignment.Left
    text.Font = Enum.Font.Gotham
    text.Parent = frame
    
    local state = defaultState or false
    
    checkbox.MouseButton1Click:Connect(function()
        state = not state
        checkMark.Visible = state
    end)
    
    return frame, function() return state end, function(newState)
        state = newState
        checkMark.Visible = state
    end
end

-- ============================================
-- FUNÇÃO SUB-CHECKBOX (indentado)
-- ============================================

local function createSubCheckbox(parent, yPos, label, defaultState)
    local frame = Instance.new("Frame")
    frame.Size = UDim2.new(1, 0, 0, 25)
    frame.Position = UDim2.new(0, 0, 0, yPos)
    frame.BackgroundTransparency = 1
    frame.Parent = parent
    
    local checkbox = Instance.new("TextButton")
    checkbox.Size = UDim2.new(0, 14, 0, 14)
    checkbox.Position = UDim2.new(0.06, 0, 0.5, -7)
    checkbox.BackgroundColor3 = Color3.fromRGB(25, 30, 45)
    checkbox.BackgroundTransparency = 0.3
    checkbox.Text = ""
    checkbox.BorderSizePixel = 1
    checkbox.BorderColor3 = Color3.fromRGB(60, 60, 80)
    checkbox.Parent = frame
    
    local checkCorner = Instance.new("UICorner")
    checkCorner.CornerRadius = UDim.new(0, 2)
    checkCorner.Parent = checkbox
    
    local checkMark = Instance.new("TextLabel")
    checkMark.Size = UDim2.new(1, 0, 1, 0)
    checkMark.BackgroundTransparency = 1
    checkMark.Text = "✓"
    checkMark.TextColor3 = Color3.fromRGB(80, 200, 255)
    checkMark.TextSize = 12
    checkMark.Font = Enum.Font.GothamBold
    checkMark.Visible = defaultState or false
    checkMark.Parent = checkbox
    
    local text = Instance.new("TextLabel")
    text.Size = UDim2.new(0.85, 0, 1, 0)
    text.Position = UDim2.new(0.12, 0, 0, 0)
    text.BackgroundTransparency = 1
    text.Text = label
    text.TextColor3 = Color3.fromRGB(160, 170, 200)
    text.TextSize = 12
    text.TextXAlignment = Enum.TextXAlignment.Left
    text.Font = Enum.Font.Gotham
    text.Parent = frame
    
    local state = defaultState or false
    
    checkbox.MouseButton1Click:Connect(function()
        state = not state
        checkMark.Visible = state
    end)
    
    return frame, function() return state end, function(newState)
        state = newState
        checkMark.Visible = state
    end
end

-- ============================================
-- FUNÇÃO SLIDER ESTILO WINTER
-- ============================================

local function createWinterSlider(parent, yPos, label, min, max, default, showLabel)
    local frame = Instance.new("Frame")
    frame.Size = UDim2.new(1, 0, 0, 30)
    frame.Position = UDim2.new(0, 0, 0, yPos)
    frame.BackgroundTransparency = 1
    frame.Parent = parent
    
    local text = Instance.new("TextLabel")
    text.Size = UDim2.new(0.35, 0, 1, 0)
    text.Position = UDim2.new(0.02, 0, 0, 0)
    text.BackgroundTransparency = 1
    text.Text = label
    text.TextColor3 = Color3.fromRGB(160, 170, 200)
    text.TextSize = 12
    text.TextXAlignment = Enum.TextXAlignment.Left
    text.Font = Enum.Font.Gotham
    text.Parent = frame
    
    local valueLabel = Instance.new("TextLabel")
    valueLabel.Size = UDim2.new(0.1, 0, 1, 0)
    valueLabel.Position = UDim2.new(0.85, 0, 0, 0)
    valueLabel.BackgroundTransparency = 1
    valueLabel.Text = tostring(default)
    valueLabel.TextColor3 = Color3.fromRGB(80, 200, 255)
    valueLabel.TextSize = 12
    valueLabel.TextXAlignment = Enum.TextXAlignment.Right
    valueLabel.Font = Enum.Font.GothamBold
    valueLabel.Parent = frame
    
    local sliderBg = Instance.new("Frame")
    sliderBg.Size = UDim2.new(0.45, 0, 0, 4)
    sliderBg.Position = UDim2.new(0.38, 0, 0.5, -2)
    sliderBg.BackgroundColor3 = Color3.fromRGB(30, 35, 50)
    sliderBg.BackgroundTransparency = 0.5
    sliderBg.BorderSizePixel = 0
    sliderBg.Parent = frame
    
    local sliderCorner = Instance.new("UICorner")
    sliderCorner.CornerRadius = UDim.new(1, 0)
    sliderCorner.Parent = sliderBg
    
    local fill = Instance.new("Frame")
    fill.Size = UDim2.new((default - min) / (max - min), 0, 1, 0)
    fill.BackgroundColor3 = Color3.fromRGB(80, 200, 255)
    fill.BorderSizePixel = 0
    fill.Parent = sliderBg
    
    local fillCorner = Instance.new("UICorner")
    fillCorner.CornerRadius = UDim.new(1, 0)
    fillCorner.Parent = fill
    
    local value = default or 0
    local dragging = false
    
    local function updateSlider(mouseX)
        local relX = math.clamp((mouseX - sliderBg.AbsolutePosition.X) / sliderBg.AbsoluteSize.X, 0, 1)
        value = math.round(min + (max - min) * relX)
        fill.Size = UDim2.new(relX, 0, 1, 0)
        valueLabel.Text = tostring(value)
    end
    
    sliderBg.InputBegan:Connect(function(input)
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
    
    return frame, function() return value end, function(newValue)
        value = math.clamp(newValue, min, max)
        local relX = (value - min) / (max - min)
        fill.Size = UDim2.new(relX, 0, 1, 0)
        valueLabel.Text = tostring(value)
    end
end

-- ============================================
-- FUNÇÃO TÍTULO DE SEÇÃO
-- ============================================

local function createSectionTitle(parent, yPos, titleText, color)
    local frame = Instance.new("Frame")
    frame.Size = UDim2.new(1, 0, 0, 25)
    frame.Position = UDim2.new(0, 0, 0, yPos)
    frame.BackgroundTransparency = 1
    frame.Parent = parent
    
    local text = Instance.new("TextLabel")
    text.Size = UDim2.new(1, 0, 1, 0)
    text.Position = UDim2.new(0.02, 0, 0, 0)
    text.BackgroundTransparency = 1
    text.Text = "## " .. titleText
    text.TextColor3 = color or Color3.fromRGB(80, 200, 255)
    text.TextSize = 13
    text.TextXAlignment = Enum.TextXAlignment.Left
    text.Font = Enum.Font.GothamBold
    text.Parent = frame
    
    return frame
end

-- ============================================
-- FUNÇÃO LINHA SEPARADORA
-- ============================================

local function createSeparator(parent, yPos)
    local frame = Instance.new("Frame")
    frame.Size = UDim2.new(0.96, 0, 0, 1)
    frame.Position = UDim2.new(0.02, 0, 0, yPos)
    frame.BackgroundColor3 = Color3.fromRGB(40, 45, 65)
    frame.BackgroundTransparency = 0.5
    frame.BorderSizePixel = 0
    frame.Parent = parent
    return frame
end

-- ============================================
-- SCROLLING FRAME (pra caber tudo)
-- ============================================

local scrollFrame = Instance.new("ScrollingFrame")
scrollFrame.Size = UDim2.new(1, 0, 1, -45)
scrollFrame.Position = UDim2.new(0, 0, 0, 45)
scrollFrame.BackgroundTransparency = 1
scrollFrame.BorderSizePixel = 0
scrollFrame.CanvasSize = UDim2.new(0, 0, 0, 900)
scrollFrame.ScrollBarThickness = 4
scrollFrame.ScrollBarImageColor3 = Color3.fromRGB(80, 200, 255)
scrollFrame.ScrollBarImageTransparency = 0.5
scrollFrame.Parent = menu

-- Container principal (dentro do scroll)
local container = Instance.new("Frame")
container.Size = UDim2.new(1, 0, 0, 850)
container.BackgroundTransparency = 1
container.Parent = scrollFrame

-- ============================================
-- ORGANIZAÇÃO DO MENU - DUAS COLUNAS
-- ============================================

-- COLUNA ESQUERDA
local colLeft = Instance.new("Frame")
colLeft.Size = UDim2.new(0.5, -2, 1, 0)
colLeft.BackgroundTransparency = 1
colLeft.Parent = container

-- COLUNA DIREITA
local colRight = Instance.new("Frame")
colRight.Size = UDim2.new(0.5, -2, 1, 0)
colRight.Position = UDim2.new(0.5, 2, 0, 0)
colRight.BackgroundTransparency = 1
colRight.Parent = container

-- ============================================
-- ═══ COLUNA ESQUERDA ═══
-- ============================================

local y = 5

-- Título: Aimbot
createSectionTitle(colLeft, y, "Aimbot", Color3.fromRGB(80, 200, 255))
y = y + 28

-- AIM ASSIST
createSectionTitle(colLeft, y, "AIM ASSIST", Color3.fromRGB(150, 160, 200))
y = y + 22

local cb1, getAimbot = createCheckbox(colLeft, y, "Aimbot", true)
y = y + 28

local cb2, getMemory = createSubCheckbox(colLeft, y, "Memory", true)
y = y + 25

local cb3, getHead = createSubCheckbox(colLeft, y, "Head", true)
y = y + 25

-- Use FOV (checkbox com slider)
local cb4, getUseFOV = createSubCheckbox(colLeft, y, "Use FOV", true)
y = y + 25

local slider1, getFOVSize = createWinterSlider(colLeft, y, "FOV Size:", 1, 360, 17)
y = y + 32

local cb5, getDrawFOV = createSubCheckbox(colLeft, y, "Draw FOV", false)
y = y + 25

local cb6, getBacktrack = createSubCheckbox(colLeft, y, "Backtrack", false)
y = y + 25

local cb7, getNPCCheck = createSubCheckbox(colLeft, y, "NPC Check", true)
y = y + 25

-- Alive
local cb8, getAlive = createSubCheckbox(colLeft, y, "Alive", true)
y = y + 25

createSeparator(colLeft, y)
y = y + 10

-- SMOOTHING
createSectionTitle(colLeft, y, "SMOOTHING", Color3.fromRGB(150, 160, 200))
y = y + 22

local slider2, getSmoothing = createWinterSlider(colLeft, y, "Smoothing:", 0, 30, 10)
y = y + 32

-- ============================================
-- ═══ COLUNA DIREITA ═══
-- ============================================

local y2 = 5

-- Título: SILENT AIM
createSectionTitle(colRight, y2, "SILENT AIM", Color3.fromRGB(255, 150, 80))
y2 = y2 + 28

local cb9, getSilent = createCheckbox(colRight, y2, "Silent Aim", false)
y2 = y2 + 28

local cb10, getMouse = createSubCheckbox(colRight, y2, "Mouse", false)
y2 = y2 + 25

local cb11, getUseFOV2 = createSubCheckbox(colRight, y2, "Use FOV", true)
y2 = y2 + 25

local slider3, getFOVSize2 = createWinterSlider(colRight, y2, "FOV Size:", 1, 360, 107)
y2 = y2 + 32

local cb12, getPrediction = createSubCheckbox(colRight, y2, "Prediction", false)
y2 = y2 + 25

local cb13, getDrawFOV2 = createSubCheckbox(colRight, y2, "Draw FOV", false)
y2 = y2 + 25

local cb14, getHead2 = createSubCheckbox(colRight, y2, "Head", true)
y2 = y2 + 25

local cb15, getNPCCheck2 = createSubCheckbox(colRight, y2, "NPC Check", true)
y2 = y2 + 25

local cb16, getAlive2 = createSubCheckbox(colRight, y2, "Alive", true)
y2 = y2 + 25

local cb17, getSnapline = createSubCheckbox(colRight, y2, "Snapline", false)
y2 = y2 + 25

createSeparator(colRight, y2)
y2 = y2 + 10

-- TRIGGERBOT
createSectionTitle(colRight, y2, "TRIGGERBOT", Color3.fromRGB(255, 80, 80))
y2 = y2 + 22

local cb18, getTriggerbot = createCheckbox(colRight, y2, "Triggerbot", false)
y2 = y2 + 28

local cb19, getAll = createSubCheckbox(colRight, y2, "All", false)
y2 = y2 + 25

local slider4, getBodyRadius = createWinterSlider(colRight, y2, "Body Radius:", 0, 50, 10)
y2 = y2 + 32

local cb20, getBurstMode = createSubCheckbox(colRight, y2, "Burst Mode", false)
y2 = y2 + 25

local cb21, getUseRange = createSubCheckbox(colRight, y2, "Use Range", false)
y2 = y2 + 25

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
-- ATALHO (F2) e FUNÇÃO DE GET ALL
-- ============================================

UserInputService.InputBegan:Connect(function(input, gameProcessed)
    if gameProcessed then return end
    if input.KeyCode == Enum.KeyCode.F2 then
        menu.Visible = not menu.Visible
    end
end)

-- ============================================
-- FUNÇÃO PARA PEGAR TODOS OS VALORES
-- ============================================

function GetWinterValues()
    return {
        -- Aimbot
        aimbot = getAimbot(),
        memory = getMemory(),
        head = getHead(),
        useFOV = getUseFOV(),
        fovSize = getFOVSize(),
        drawFOV = getDrawFOV(),
        backtrack = getBacktrack(),
        npcCheck = getNPCCheck(),
        alive = getAlive(),
        smoothing = getSmoothing(),
        
        -- Silent Aim
        silentAim = getSilent(),
        mouse = getMouse(),
        useFOV2 = getUseFOV2(),
        fovSize2 = getFOVSize2(),
        prediction = getPrediction(),
        drawFOV2 = getDrawFOV2(),
        head2 = getHead2(),
        npcCheck2 = getNPCCheck2(),
        alive2 = getAlive2(),
        snapline = getSnapline(),
        
        -- Triggerbot
        triggerbot = getTriggerbot(),
        all = getAll(),
        bodyRadius = getBodyRadius(),
        burstMode = getBurstMode(),
        useRange = getUseRange()
    }
end

-- ============================================
-- DEBUG (mostra valores no console)
-- ============================================

spawn(function()
    while wait(3) do
        local vals = GetWinterValues()
        -- print("❄️ WINTER VALUES:", vals)
    end
end)

-- ============================================
-- STATUS NO CONSOLE
-- ============================================

print("❄️ WINTER BETA CARREGADO!")
print("📌 Aperte F2 para abrir/fechar")
print("🎯 Menu estilo Winter Beta")
