# Mm2babapiro
local Players = game:GetService("Players")
local Player = Players.LocalPlayer
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local RunService = game:GetService("RunService")
local TweenService = game:GetService("TweenService") -- Animasyonlar için

-- --- GUI ANA YAPI ---
local ScreenGui = Instance.new("ScreenGui", game.CoreGui)

-- 1. KÜÇÜK LOGO (Aç/Kapat Butonu)
local MenuButton = Instance.new("TextButton", ScreenGui)
MenuButton.Size = UDim2.new(0, 60, 0, 60)
MenuButton.Position = UDim2.new(0, 10, 0.4, 0)
MenuButton.BackgroundColor3 = Color3.fromRGB(40, 40, 150)
MenuButton.Text = "YAGO"
MenuButton.TextColor3 = Color3.new(1, 1, 1)
MenuButton.Font = Enum.Font.GothamBold
MenuButton.TextSize = 14
local LogoCorner = Instance.new("UICorner", MenuButton)
LogoCorner.CornerRadius = UDim.new(0, 30) -- Yuvarlak Logo

-- 2. ANA PANEL (Başlangıçta Görünmez ve Küçük)
local Main = Instance.new("Frame", ScreenGui)
Main.Name = "YagoMain"
Main.Size = UDim2.new(0, 0, 0.5, 0) -- Başlangıç genişliği 0
Main.Position = UDim2.new(0.05, 0, 0.25, 0)
Main.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
Main.BorderSizePixel = 0
Main.ClipsDescendants = true -- İçindekiler panel büyüdükçe görünsün
Main.Visible = false

local MainCorner = Instance.new("UICorner", Main)
MainCorner.CornerRadius = UDim.new(0, 12)

-- Kaydırma Alanı (Butonlar buraya gelecek)
local ScrollFrame = Instance.new("ScrollingFrame", Main)
ScrollFrame.Size = UDim2.new(1, -10, 0.85, 0)
ScrollFrame.Position = UDim2.new(0, 5, 0.12, 0)
ScrollFrame.BackgroundTransparency = 1
ScrollFrame.CanvasSize = UDim2.new(0, 0, 1.2, 0)
ScrollFrame.ScrollBarThickness = 4

local UIList = Instance.new("UIListLayout", ScrollFrame)
UIList.Padding = UDim.new(0, 8)
UIList.HorizontalAlignment = Enum.HorizontalAlignment.Center

-- Başlık
local Title = Instance.new("TextLabel", Main)
Title.Size = UDim2.new(1, 0, 0.1, 0)
Title.Text = "YAGO HUB - MM2"
Title.TextColor3 = Color3.fromRGB(255, 255, 255)
Title.BackgroundColor3 = Color3.fromRGB(40, 40, 150)
Title.Font = Enum.Font.GothamBold

-- --- ANİMASYON FONKSİYONU ---
local isOpen = false
MenuButton.MouseButton1Click:Connect(function()
    if not isOpen then
        Main.Visible = true
        Main:TweenSize(UDim2.new(0, 220, 0.5, 0), "Out", "Quart", 0.5, true) -- Yarım ekran genişleme
        isOpen = true
    else
        Main:TweenSize(UDim2.new(0, 0, 0.5, 0), "In", "Quart", 0.5, true, function()
            Main.Visible = false
        end)
        isOpen = false
    end
end)

-- --- BUTON OLUŞTURUCU ---
local function createBtn(text, callback)
    local btn = Instance.new("TextButton", ScrollFrame)
    btn.Size = UDim2.new(0.9, 0, 0, 40)
    btn.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
    btn.Text = text
    btn.TextColor3 = Color3.new(1, 1, 1)
    btn.Font = Enum.Font.Gotham
    btn.TextSize = 14
    Instance.new("UICorner", btn)
    btn.MouseButton1Click:Connect(function() callback(btn) end)
end

-- --- ÖZELLİKLER (SIRA SIRA) ---

createBtn("⚠️ KATİLİ İHBAR ET", function()
    for _, v in pairs(Players:GetPlayers()) do
        if v.Character and (v.Backpack:FindFirstChild("Knife") or v.Character:FindFirstChild("Knife")) then
            ReplicatedStorage.DefaultChatSystemChatEvents.SayMessageRequest:FireServer("🦅 YAGO HUB TESPİTİ: KATİL " .. v.DisplayName:upper(), "All")
            break
        end
    end
end)

local autoGetGun = false
createBtn("Oto Silah (Işınlan)", function(btn)
    autoGetGun = not autoGetGun
    btn.BackgroundColor3 = autoGetGun and Color3.fromRGB(0, 150, 0) or Color3.fromRGB(40, 40, 40)
    task.spawn(function()
        while autoGetGun do
            local gd = workspace:FindFirstChild("GunDrop") or workspace:FindFirstChild("Gun")
            if gd and Player.Character:FindFirstChild("HumanoidRootPart") then
                Player.Character.HumanoidRootPart.CFrame = gd.CFrame
            end
            task.wait(0.2)
        end
    end)
end)

createBtn("Yago Vision (ESP)", function()
    for _, v in pairs(Players:GetPlayers()) do
        if v.Character and v ~= Player then
            if v.Character:FindFirstChild("Highlight") then v.Character.Highlight:Destroy() end
            local hl = Instance.new("Highlight", v.Character)
            if v.Backpack:FindFirstChild("Knife") or v.Character:FindFirstChild("Knife") then
                hl.FillColor = Color3.fromRGB(255, 0, 0)
            elseif v.Backpack:FindFirstChild("Gun") or v.Character:FindFirstChild("Gun") then
                hl.FillColor = Color3.fromRGB(0, 0, 255)
            end
        end
    end
end)

createBtn("Yago Speed (70)", function()
    Player.Character.Humanoid.WalkSpeed = 70
end)

local nc = false
createBtn("Noclip (Duvar)", function(btn)
    nc = not nc
    btn.BackgroundColor3 = nc and Color3.fromRGB(150, 0, 0) or Color3.fromRGB(40, 40, 40)
end)

RunService.Stepped:Connect(function()
    if nc and Player.Character then
        for _, p in pairs(Player.Character:GetDescendants()) do
            if p:IsA("BasePart") then p.CanCollide = false end
        end
    end
end)

createBtn("Hızı Sıfırla", function()
    Player.Character.Humanoid.WalkSpeed = 16
end)
