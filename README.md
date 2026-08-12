-- Menu Universal pra Roblox
local screenGui = Instance.new("ScreenGui")
screenGui.Parent = game.Players.LocalPlayer.PlayerGui

-- Frame principal
local frame = Instance.new("Frame")
frame.Size = UDim2.new(0, 300, 0, 400)
frame.Position = UDim2.new(0.5, -150, 0.5, -200)
frame.BackgroundColor3 = Color3.fromRGB(30, 30, 40)
frame.BackgroundTransparency = 0.95
frame.BorderSizePixel = 0
frame.Parent = screenGui

-- Título
local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, 0, 0, 40)
title.Position = UDim2.new(0, 0, 0, 0)
title.BackgroundColor3 = Color3.fromRGB(50, 50, 70)
title.BackgroundTransparency = 0.5
title.Text = "🎯 AIMBOT MENU"
title.TextColor3 = Color3.fromRGB(255, 255, 255)
title.TextScaled = true
title.Font = Enum.Font.GothamBold
title.Parent = frame

-- Botão Aimbot ON/OFF
local btnAimbot = Instance.new("TextButton")
btnAimbot.Size = UDim2.new(0.8, 0, 0, 45)
btnAimbot.Position = UDim2.new(0.1, 0, 0.15, 0)
btnAimbot.BackgroundColor3 = Color3.fromRGB(60, 60, 80)
btnAimbot.Text = "🔴 Aimbot: DESLIGADO"
btnAimbot.TextColor3 = Color3.fromRGB(255, 255, 255)
btnAimbot.TextScaled = true
btnAimbot.Font = Enum.Font.Gotham
btnAimbot.Parent = frame

local aimbotAtivo = false
btnAimbot.MouseButton1Click:Connect(function()
    aimbotAtivo = not aimbotAtivo
    if aimbotAtivo then
        btnAimbot.Text = "🟢 Aimbot: LIGADO"
        btnAimbot.BackgroundColor3 = Color3.fromRGB(30, 150, 50)
        print("Aimbot ativado!")
        -- Coloca aqui a lógica do aimbot
    else
        btnAimbot.Text = "🔴 Aimbot: DESLIGADO"
        btnAimbot.BackgroundColor3 = Color3.fromRGB(60, 60, 80)
        print("Aimbot desativado!")
    end
end)

-- Botão ESP ON/OFF
local btnESP = Instance.new("TextButton")
btnESP.Size = UDim2.new(0.8, 0, 0, 45)
btnESP.Position = UDim2.new(0.1, 0, 0.35, 0)
btnESP.BackgroundColor3 = Color3.fromRGB(60, 60, 80)
btnESP.Text = "🔴 ESP: DESLIGADO"
btnESP.TextColor3 = Color3.fromRGB(255, 255, 255)
btnESP.TextScaled = true
btnESP.Font = Enum.Font.Gotham
btnESP.Parent = frame

local espAtivo = false
btnESP.MouseButton1Click:Connect(function()
    espAtivo = not espAtivo
    if espAtivo then
        btnESP.Text = "🟢 ESP: LIGADO"
        btnESP.BackgroundColor3 = Color3.fromRGB(30, 150, 50)
        print("ESP ativado!")
        -- Coloca aqui a lógica do ESP
    else
        btnESP.Text = "🔴 ESP: DESLIGADO"
        btnESP.BackgroundColor3 = Color3.fromRGB(60, 60, 80)
        print("ESP desativado!")
    end
end)

-- Botão Fechar
local btnClose = Instance.new("TextButton")
btnClose.Size = UDim2.new(0.3, 0, 0, 35)
btnClose.Position = UDim2.new(0.35, 0, 0.85, 0)
btnClose.BackgroundColor3 = Color3.fromRGB(200, 30, 30)
btnClose.Text = "✕ FECHAR"
btnClose.TextColor3 = Color3.fromRGB(255, 255, 255)
btnClose.TextScaled = true
btnClose.Font = Enum.Font.GothamBold
btnClose.Parent = frame

btnClose.MouseButton1Click:Connect(function()
    screenGui:Destroy()
    print("Menu fechado!")
end)

-- Arrastar o menu (clique no título e arraste)
local dragging = false
local dragInput, dragStart, startPos

title.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 then
        dragging = true
        dragStart = input.Position
        startPos = frame.Position
        
        input.Changed:Connect(function()
            if input.UserInputState == Enum.UserInputState.End then
                dragging = false
            end
        end)
    end
end)

title.InputChanged:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseMovement then
        dragInput = input
    end
end)

game:GetService("UserInputService").InputChanged:Connect(function(input)
    if input == dragInput and dragging then
        local delta = input.Position - dragStart
        frame.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
    end
end)
