-- LocalScript (coloque em StarterGui ou ScreenGui)
local Player = game.Players.LocalPlayer
local PlayerGui = Player:WaitForChild("PlayerGui")

-- Criar a interface
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "PainelPortas"
screenGui.ResetOnSpawn = false

local frame = Instance.new("Frame")
frame.Size = UDim2.new(0, 200, 0, 100)
frame.Position = UDim2.new(0.5, -100, 0, 50)
frame.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
frame.Parent = screenGui

local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, 0, 0, 30)
title.Text = "Controle de Portas"
title.BackgroundColor3 = Color3.fromRGB(60, 60, 60)
title.TextColor3 = Color3.fromRGB(255, 255, 255)
title.Parent = frame

local openButton = Instance.new("TextButton")
openButton.Size = UDim2.new(0, 150, 0, 40)
openButton.Position = UDim2.new(0.5, -75, 0.5, -20)
openButton.Text = "ABRIR PORTA"
openButton.BackgroundColor3 = Color3.fromRGB(0, 120, 215)
openButton.TextColor3 = Color3.fromRGB(255, 255, 255)
openButton.Parent = frame

-- Função para encontrar e abrir portas
local function abrirPorta()
    -- Procura por portas no workspace (ajuste o nome conforme necessário)
    local portas = workspace:FindFirstChild("Porta") or 
                   workspace:FindFirstChild("Door") or
                   workspace:FindFirstChild("Saida")
    
    if portas then
        -- Método 1: Se a porta tiver um script com função pública
        local doorScript = portas:FindFirstChild("DoorScript") or 
                          portas:FindFirstChild("Abrir")
        
        if doorScript and doorScript:IsA("Script") then
            -- Requisita ao servidor para abrir (depende da implementação)
            game.ReplicatedStorage:FindFirstChild("AbrirPortaEvent"):FireServer()
        
        -- Método 2: Se for uma parte que se move
        elseif portas:IsA("Model") or portas:IsA("Part") then
            -- Anima a porta (exemplo básico)
            local tweenService = game:GetService("TweenService")
            local tweenInfo = TweenInfo.new(1, Enum.EasingStyle.Quad)
            local goal = {CFrame = portas.CFrame * CFrame.new(0, 0, 5)}
            local tween = tweenService:Create(portas, tweenInfo, goal)
            tween:Play()
        end
        
        print("Porta encontrada e ação solicitada:", portas.Name)
    else
        print("Nenhuma porta encontrada. Procure por 'Porta', 'Door' ou 'Saida' no workspace.")
    end
end

-- Conectar o botão à função
openButton.MouseButton1Click:Connect(abrirPorta)

-- Adicionar à interface do jogador
screenGui.Parent = PlayerGui

-- Opcional: Botão para fechar o painel
local closeButton = Instance.new("TextButton")
closeButton.Size = UDim2.new(0, 30, 0, 30)
closeButton.Position = UDim2.new(1, -35, 0, 5)
closeButton.Text = "X"
closeButton.BackgroundColor3 = Color3.fromRGB(200, 60, 60)
closeButton.TextColor3 = Color3.fromRGB(255, 255, 255)
closeButton.Parent = frame

closeButton.MouseButton1Click:Connect(function()
    screenGui.Enabled = false
end)

-- Instruções de uso
print("Painel de controle carregado!")
print("Procura por objetos chamados 'Porta', 'Door' ou 'Saida' no workspace.")
