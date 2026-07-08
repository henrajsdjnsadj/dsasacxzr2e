_G.PararFarm = false

local Players = game:GetService("Players")
local VirtualInputManager = game:GetService("VirtualInputManager")
local Camera = workspace.CurrentCamera
local Player = Players.LocalPlayer

-- ====================================================================
-- CIRCUITO COMPLETO MAPEADO
-- ====================================================================
local Coordenadas = {
    Praia               = Vector3.new(-305.19, 254.86, 474.86),
    CalcadaRestaurante  = Vector3.new(-305.02, 254.95, 455.70),
    PortaDoRestaurante  = Vector3.new(-275.39, 256.20, 423.58),
    CorredorInterno     = Vector3.new(-273.75, 256.12, 378.21),
    PontoDeVenda        = Vector3.new(-253.49, 256.20, 379.81)
}

-- Tempo de espera pescando na praia
local TempoEsperaNaPraia = 2

-- Funções de controle do Shift (Corrida)
local function AtivarCorrida()
    VirtualInputManager:SendKeyEvent(true, Enum.KeyCode.LeftShift, false, game)
end

local function DesativarCorrida()
    VirtualInputManager:SendKeyEvent(false, Enum.KeyCode.LeftShift, false, game)
end

-- Função de movimentação estável
local function MoverGarantido(nomeDoPonto, destino)
    local char = Player.Character
    local root = char and char:FindFirstChild("HumanoidRootPart")
    local humanoid = char and char:FindFirstChildOfClass("Humanoid")
    if not root or not humanoid then return end

    local destinoAjustado = Vector3.new(destino.X, root.Position.Y, destino.Z)

    print(">> Indo para: " .. nomeDoPonto)
    humanoid:MoveTo(destinoAjustado)
    task.spawn(AtivarCorrida)

    local chegou = false
    local conexao

    conexao = humanoid.MoveToFinished:Connect(function()
        chegou = true
        conexao:Disconnect()
    end)

    local tempoInicial = os.clock()

    repeat
        task.wait(0.05)

        if root.AssemblyLinearVelocity.Magnitude < 1 then
            humanoid.Jump = true
        end
    until chegou or (os.clock() - tempoInicial > 12)

    if conexao and conexao.Connected then
        conexao:Disconnect()
    end

    DesativarCorrida()
end

-- ====================================================================
-- FUNÇÃO DE VENDA
-- ====================================================================
local function ExecutarVendaPorProporcao()
    pcall(function()
        local screenSize = Camera.ViewportSize
        local screenX = screenSize.X
        local screenY = screenSize.Y

        local cliqueX = screenX * 0.50
        local cliqueY = screenY * 0.86

        print(">> [Venda] Posicionando clique em X: " .. math.floor(cliqueX) .. " Y: " .. math.floor(cliqueY))
        print(">> Segurando botão por 5.5 segundos...")

        VirtualInputManager:SendMouseButtonEvent(cliqueX, cliqueY, 0, true, game, 1)

        task.wait(5.5)

        VirtualInputManager:SendMouseButtonEvent(cliqueX, cliqueY, 0, false, game, 1)

        print(">> [Sucesso] Processo de venda concluído.")
    end)
end

-- ====================================================================
-- LOOP PRINCIPAL
-- ====================================================================
print("=== FARM COMPLETO UNIFICADO E INTEGRADO INICIADO ===")

while not _G.PararFarm do
    print("Aguardando peixes na praia...")
    task.wait(TempoEsperaNaPraia)

    -- ==================== ROTA DE IDA ====================
    MoverGarantido("Calçada externa", Coordenadas.CalcadaRestaurante)
    task.wait(0.1)

    MoverGarantido("Alinhando na Porta", Coordenadas.PortaDoRestaurante)
    task.wait(0.1)

    MoverGarantido("Corredor Interno", Coordenadas.CorredorInterno)
    task.wait(0.1)

    MoverGarantido("Ponto de Venda Final", Coordenadas.PontoDeVenda)

    -- ==================== EXECUÇÃO DA VENDA ====================
    print("Abrindo interface de vendas...")
    task.wait(1.5)

    ExecutarVendaPorProporcao()

    task.wait(1.0)

    -- ==================== ROTA DE RETORNO ====================
    MoverGarantido("Voltando pelo Corredor", Coordenadas.CorredorInterno)
    task.wait(0.1)

    MoverGarantido("Saindo pela Porta", Coordenadas.PortaDoRestaurante)
    task.wait(0.1)

    MoverGarantido("Retornando para a Calçada", Coordenadas.CalcadaRestaurante)
    task.wait(0.1)

    MoverGarantido("Praia (Ponto Inicial)", Coordenadas.Praia)
end
