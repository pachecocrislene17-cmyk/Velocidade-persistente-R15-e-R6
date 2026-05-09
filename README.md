-- Criando a Interface
local ScreenGui = Instance.new("ScreenGui")
local MainFrame = Instance.new("Frame")
local SpeedInput = Instance.new("TextBox")
local JumpInput = Instance.new("TextBox")
local ApplyBtn = Instance.new("TextButton")
local ToggleBtn = Instance.new("TextButton")

-- Configurações de Persistência
ScreenGui.Name = "PainelMobile"
ScreenGui.Parent = game.Players.LocalPlayer:WaitForChild("PlayerGui")
ScreenGui.ResetOnSpawn = false 

-- Botão de Abrir/Fechar (Canto da tela)
ToggleBtn.Name = "BotaoAbrir"
ToggleBtn.Parent = ScreenGui
ToggleBtn.BackgroundColor3 = Color3.fromRGB(0, 150, 255)
ToggleBtn.Position = UDim2.new(0.05, 0, 0.15, 0)
ToggleBtn.Size = UDim2.new(0, 60, 0, 40)
ToggleBtn.Text = "MENU"
ToggleBtn.TextColor3 = Color3.new(1, 1, 1)
ToggleBtn.Font = Enum.Font.SourceSansBold

-- Janela Principal
MainFrame.Name = "JanelaPrincipal"
MainFrame.Parent = ScreenGui
MainFrame.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
MainFrame.Position = UDim2.new(0.5, -75, 0.4, 0)
MainFrame.Size = UDim2.new(0, 150, 0, 180)
MainFrame.BorderSizePixel = 2
MainFrame.Active = true

-- Inputs (Campos de Texto)
SpeedInput.Size = UDim2.new(0.8, 0, 0, 35)
SpeedInput.Position = UDim2.new(0.1, 0, 0.15, 0)
SpeedInput.PlaceholderText = "Velocidade"
SpeedInput.Text = "16"
SpeedInput.Parent = MainFrame

JumpInput.Size = UDim2.new(0.8, 0, 0, 35)
JumpInput.Position = UDim2.new(0.1, 0, 0.45, 0)
JumpInput.PlaceholderText = "Pulo"
JumpInput.Text = "50"
JumpInput.Parent = MainFrame

-- Botão Aplicar
ApplyBtn.Size = UDim2.new(0.8, 0, 0, 40)
ApplyBtn.Position = UDim2.new(0.1, 0, 0.75, 0)
ApplyBtn.Text = "APLICAR"
ApplyBtn.BackgroundColor3 = Color3.fromRGB(0, 180, 80)
ApplyBtn.TextColor3 = Color3.new(1, 1, 1)
ApplyBtn.Font = Enum.Font.SourceSansBold
ApplyBtn.Parent = MainFrame

--- Lógica de Movimentação (Arraste Suave para Mobile) ---
local dragging, dragInput, dragStart, startPos
MainFrame.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
        dragging = true
        dragStart = input.Position
        startPos = MainFrame.Position
    end
end)

MainFrame.InputChanged:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then
        dragInput = input
    end
end)

game:GetService("UserInputService").InputChanged:Connect(function(input)
    if input == dragInput and dragging then
        local delta = input.Position - dragStart
        MainFrame.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
    end
end)

MainFrame.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
        dragging = false
    end
end)

--- Lógica de Velocidade e Pulo ---
local player = game.Players.LocalPlayer
local v_speed = 16
local v_jump = 50

local function atualizarPersonagem(char)
    local hum = char:WaitForChild("Humanoid", 10)
    if hum then
        hum.WalkSpeed = v_speed
        hum.JumpPower = v_jump
        hum.UseJumpPower = true -- Importante para R15
    end
end

ApplyBtn.MouseButton1Click:Connect(function()
    v_speed = tonumber(SpeedInput.Text) or 16
    v_jump = tonumber(JumpInput.Text) or 50
    if player.Character then
        atualizarPersonagem(player.Character)
    end
end)

ToggleBtn.MouseButton1Click:Connect(function()
    MainFrame.Visible = not MainFrame.Visible
end)

player.CharacterAdded:Connect(atualizarPersonagem)
if player.Character then atualizarPersonagem(player.Character) end
