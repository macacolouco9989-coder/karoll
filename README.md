-- ============================================
-- ❄️ KAOLS BETA MENU
-- ============================================

-- 6. Barra do topo (cinza escuro)
local topBar = Instance.new("Frame")
topBar.Size = UDim2.new(1, 0, 0, 45)
topBar.BackgroundColor3 = Color3.fromRGB(45, 45, 45) -- Cinza escuro
topBar.BorderSizePixel = 0
topBar.Parent = menu

-- 7. Deixa o topo com cantos arredondados só em cima
local topCorner = Instance.new("UICorner")
topCorner.CornerRadius = UDim.new(0, 12)
topCorner.Parent = topBar

-- 8. Título do menu
local title = Instance.new("TextLabel")
title.Size = UDim2.new(0.7, 0, 1, 0)
title.Position = UDim2.new(0.05, 0, 0, 0)
title.BackgroundTransparency = 1
title.Text = "MENU"
title.TextColor3 = Color3.fromRGB(200, 200, 200) -- Cinza claro
title.TextSize = 20
title.TextXAlignment = Enum.TextXAlignment.Left
title.Font = Enum.Font.GothamBold
title.Parent = topBar

-- 9. Subtítulo (versão)
local version = Instance.new("TextLabel")
version.Size = UDim2.new(0.3, 0, 1, 0)
version.Position = UDim2.new(0.65, 0, 0, 0)
version.BackgroundTransparency = 1
version.Text = "v1.0"
version.TextColor3 = Color3.fromRGB(120, 120, 120) -- Cinza médio
version.TextSize = 12
version.TextXAlignment = Enum.TextXAlignment.Right
version.Font = Enum.Font.Gotham
version.Parent = topBar
