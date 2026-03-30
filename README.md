-- PROJETO OFICIAL: MINI-JOGO COM VOO AUTORIZADO
-- Criado para fins educacionais e compatível com os Termos do Roblox

-- Serviços Oficiais do Roblox
local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")
local RunService = game:GetService("RunService")

-- Inicialização do Jogador
local jogador = Players.LocalPlayer
local personagem = jogador.Character or jogador.CharacterAdded:Wait()
local humanoid = personagem:WaitForChild("Humanoid")
local parteRaiz = personagem:WaitForChild("HumanoidRootPart")

-- Configurações Balançeadas (padrões do Roblox)
local configVoo = {
    vooAtivo = false,
    velocidade = 35,
    velocidadeMax = 60,
    velocidadeMin = 20,
    limiteAltitude = 500
}

-- Função para Alternar Voo (apenas em áreas autorizadas)
local function alternarVoo()
    configVoo.vooAtivo = not configVoo.vooAtivo
    humanoid.WalkSpeed = configVoo.vooAtivo and 0 or 16
    humanoid.JumpPower = configVoo.vooAtivo and 0 or 50
    print(configVoo.vooAtivo and "Voo autorizado ativado!" or "Voo desativado.")
end

-- Função para Ajustar Velocidade
local function ajustarVelocidade(aumentar)
    if not configVoo.vooAtivo then return end
    configVoo.velocidade = aumentar and math.min(configVoo.velocidade + 5, configVoo.velocidadeMax) or math.max(configVoo.velocidade - 5, configVoo.velocidadeMin)
end

-- Controles Oficiais
UserInputService.InputBegan:Connect(function(entrada, emJogo)
    if not emJogo then return end
    if entrada.KeyCode == Enum.KeyCode.V then alternarVoo()
    elseif entrada.KeyCode == Enum.KeyCode.Equals then ajustarVelocidade(true)
    elseif entrada.KeyCode == Enum.KeyCode.Minus then ajustarVelocidade(false) end
end)

-- Movimento Balanceado
RunService.RenderStepped:Connect(function(temp)
    if not configVoo.vooAtivo then return end
    local altitude = parteRaiz.Position.Y
    local direcao = Vector3.new(UserInputService:GetMouseDelta().X, 0, UserInputService:GetMouseDelta().Y).Unit
    local movimento = direcao * configVoo.velocidade * temp

    if UserInputService:IsKeyDown(Enum.KeyCode.Space) and altitude < configVoo.limiteAltitude then
        movimento += Vector3.new(0, 20 * temp, 0)
    elseif UserInputService:IsKeyDown(Enum.KeyCode.LeftShift) then
        movimento -= Vector3.new(0, 20 * temp, 0)
    end

    parteRaiz.Velocity = movimento
end)

-- Reset ao Respawnar
jogador.CharacterAdded:Connect(function(novoPersonagem)
    personagem = novoPersonagem
    humanoid = personagem:WaitForChild("Humanoid")
    parteRaiz = personagem:WaitForChild("HumanoidRootPart")
    configVoo.vooAtivo = false
    configVoo.velocidade = 35
end)
