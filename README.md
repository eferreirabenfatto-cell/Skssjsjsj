local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")
local RunService = game:GetService("RunService")

local p = Players.LocalPlayer
local c = p.Character or p.CharacterAdded:Wait()
local h = c:WaitForChild("Humanoid")
local hrp = c:WaitForChild("HumanoidRootPart")

local voando = false
local vel = 50
local maxAlt = 1000

local function altVoo()
    voando = not voando
    h.WalkSpeed = voando and 0 or 16
    h.JumpPower = voando and 0 or 50
end

local function ajusVel(aum)
    if not voando then return end
    vel = aum and math.min(vel+5,120) or math.max(vel-5,10)
end

UserInputService.InputBegan:Connect(function(i)
    if i.KeyCode == Enum.KeyCode.V then altVoo()
    elseif i.KeyCode == Enum.KeyCode.Equals or i.KeyCode == Enum.KeyCode.Plus then ajusVel(true)
    elseif i.KeyCode == Enum.KeyCode.Minus then ajusVel(false) end
end)

RunService.RenderStepped:Connect(function(dt)
    if not voando then return end
    local alt = hrp.Position.Y
    local delta = UserInputService:GetMouseDelta()
    local mov = Vector3.new(delta.X,0,delta.Y).Unit * vel * dt
    if UserInputService:IsKeyDown(Enum.KeyCode.Space) and alt < maxAlt then
        mov += Vector3.new(0,25*dt,0)
    elseif UserInputService:IsKeyDown(Enum.KeyCode.LeftShift) then
        mov -= Vector3.new(0,25*dt,0)
    end
    hrp.Velocity = mov
end)

p.CharacterAdded:Connect(function(nc)
    c = nc; h = c:WaitForChild("Humanoid"); hrp = c:WaitForChild("HumanoidRootPart"); voando = false; vel = 50
end)
