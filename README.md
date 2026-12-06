repeat task.wait(0.05) until game:IsLoaded()

if _G.KANLINNIA_CLEANUP then
    pcall(_G.KANLINNIA_CLEANUP)
    task.wait(0.15)
end

local SCRIPT_VERSION = "V3.00"
local SCRIPT_NAME = "KANLINNIA hubX 喜蝦"

local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local Workspace = game:GetService("Workspace")
local TweenService = game:GetService("TweenService")
local UserInputService = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local Lighting = game:GetService("Lighting")
local CollectionService = game:GetService("CollectionService")
local VirtualUser = game:GetService("VirtualUser")
local CoreGui = game:GetService("CoreGui")

local LocalPlayer = Players.LocalPlayer
local PlayerGui = LocalPlayer:WaitForChild("PlayerGui")
local Camera = Workspace.CurrentCamera
local EnemiesFolder = Workspace:WaitForChild("Enemies")
local WorldOrigin = Workspace:WaitForChild("_WorldOrigin")
local Remotes = ReplicatedStorage:WaitForChild("Remotes")
local CommF_ = Remotes:WaitForChild("CommF_")
local CommE = Remotes:FindFirstChild("CommE")
local Modules = ReplicatedStorage:WaitForChild("Modules")
local NetModule = Modules:WaitForChild("Net")
local RegisterAttack = NetModule:WaitForChild("RE/RegisterAttack")
local RegisterHit = NetModule:WaitForChild("RE/RegisterHit")

local placeId = game.PlaceId
local Sea1 = (placeId == 2753915549 or placeId == 85211729168715)
local Sea2 = (placeId == 4442272183 or placeId == 79091703265657)
local Sea3 = (placeId == 7449423635 or placeId == 100117331123089)
local SeaTag = Sea3 and "第三海" or (Sea2 and "第二海" or (Sea1 and "第一海" or "未知海域"))

--// ==========================================
--// 全域狀態與預設設定
--// ==========================================
local Config = {
    WeaponTool = "Melee",
    TweenSpeed = 300,
    FarmDistance = 6,
    BringMob = true,
    BringRadius = 350,
    AutoPunch = true,
    FastAttack = true,
    AutoSkill = true,
    SkillZ = true,
    SkillX = true,
    SkillC = true,
    AutoHaki = true,
    AutoKen = false,
    AutoRaceSkillT = false,
    AutoSafeMode = false,
    SafeHealthPct = 28,
    WaterWalk = false,
    InfiniteJump = false,

    AutoFarmLevel = false,
    AutoFarmNearest = false,
    AutoFarmMastery = false,
    MasteryHealthPct = 25,
    AutoCollectChest = false,
    ChooseBoss = "",
    AutoAttackBoss = false,
    AutoAttackAllBoss = false,
    ChooseMaterial = "",
    AutoFarmMaterial = false,

    AutoFarmBones = false,
    AutoCakePrince = false,
    AutoEliteHunter = false,
    AutoPiratesSea = false,
    AutoFactory = false,
    AutoBartilo = false,
    AutoDragonDojo = false,
    AutoRainbowHaki = false,

    SelectChip = "Flame",
    AutoRaid = false,

    SelectBoat = "Guardian",
    BoatSpeed = 240,
    AutoSailSea = false,
    AutoFarmSea = false,
    AutoMirageIsland = false,
    AutoCollectAzureEmber = false,
    SelectBait = "Basic Bait",
    AutoBuyBait = true,
    AutoFishing = false,

    AutoRaceV2 = false,
    AutoRaceV3 = false,
    SelectedRaceDoor = "自動偵測當前種族 (Auto)",
    AutoRaceV4Trial = false,
    AutoRaceV4Awaken = false,

    SelectedIsland = "",
    SelectedStat = "Melee",
    AutoStats = false,
    AutoRandomFruit = false,
    AutoFindFruit = false,
    AutoStoreFruit = false,

    ESPFruit = false,
    ESPChest = false,
    ESPPlayer = false,
    ESPIsland = false
}

local State = {
    Running = true,
    StatusText = "待機中",
    Connections = {},
    ActiveTween = nil,
    LastTweenTarget = nil,
    LastTweenTick = 0,
    Teleporting = false,
    CachedSessionID = nil,
    GCCombatController = nil,
    GCSendHits = nil,
    QuestTryCount = 0,
    LastQuestNpcName = "",
    ToggleSetters = {},
    LearnedRemotes = {},
    LearnedNPCs = {}
}

--// ==========================================
--// 清除左上角殘留舊介面或官方 Rayfield 膠囊
--// ==========================================
local function PurgeTopLeftArtifacts()
    local targets = { CoreGui, PlayerGui }
    pcall(function() if type(gethui) == "function" then table.insert(targets, gethui()) end end)
    for _, root in ipairs(targets) do
        for _, gui in ipairs(root:GetChildren()) do
            if gui:IsA("ScreenGui") and (gui.Name:find("Rayfield") or gui.Name:find("KANLINNIA_LG")) then
                gui:Destroy()
            end
        end
    end
end
PurgeTopLeftArtifacts()

--// ==========================================
--// Liquid Glass 液態玻璃原生 UI 引擎 (零外部依賴、無左上角膠囊)
--// ==========================================
local LiquidGlass = {}

function LiquidGlass:CreateWindow(titleText, subtitleText)
    local guiParent = CoreGui
    pcall(function() if type(gethui) == "function" then guiParent = gethui() end end)

    local screenGui = Instance.new("ScreenGui")
    screenGui.Name = "KANLINNIA_LG_UI"
    screenGui.ResetOnSpawn = false
    screenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
    screenGui.IgnoreGuiInset = true
    screenGui.Parent = guiParent

    -- 縮小後的頂部置中液態玻璃膠囊 (完全不放左上角)
    local miniPill = Instance.new("TextButton")
    miniPill.Name = "MiniRestorePill"
    miniPill.Size = UDim2.new(0, 210, 0, 34)
    miniPill.Position = UDim2.new(0.5, -105, 0, 12)
    miniPill.BackgroundColor3 = Color3.fromRGB(18, 22, 30)
    miniPill.BackgroundTransparency = 0.18
    miniPill.BorderSizePixel = 0
    miniPill.Text = "◈  " .. titleText
    miniPill.TextColor3 = Color3.fromRGB(245, 248, 255)
    miniPill.Font = Enum.Font.GothamBold
    miniPill.TextSize = 13
    miniPill.AutoButtonColor = false
    miniPill.Visible = false
    miniPill.Parent = screenGui

    local pillCorner = Instance.new("UICorner")
    pillCorner.CornerRadius = UDim.new(1, 0)
    pillCorner.Parent = miniPill

    local pillStroke = Instance.new("UIStroke")
    pillStroke.Color = Color3.fromRGB(255, 255, 255)
    pillStroke.Transparency = 0.62
    pillStroke.Thickness = 1.2
    pillStroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
    pillStroke.Parent = miniPill

    local pillGrad = Instance.new("UIGradient")
    pillGrad.Rotation = 35
    pillGrad.Color = ColorSequence.new({
        ColorSequenceKeypoint.new(0, Color3.fromRGB(255, 255, 255)),
        ColorSequenceKeypoint.new(0.5, Color3.fromRGB(130, 195, 255)),
        ColorSequenceKeypoint.new(1, Color3.fromRGB(255, 255, 255))
    })
    pillGrad.Parent = pillStroke

    -- 主視窗容器 (Liquid Glass 磨砂半透明層)
    local mainFrame = Instance.new("Frame")
    mainFrame.Name = "MainGlassFrame"
    mainFrame.Size = UDim2.new(0, 620, 0, 410)
    mainFrame.Position = UDim2.new(0.5, -310, 0.5, -205)
    mainFrame.BackgroundColor3 = Color3.fromRGB(14, 17, 24)
    mainFrame.BackgroundTransparency = 0.16
    mainFrame.BorderSizePixel = 0
    mainFrame.ClipsDescendants = true
    mainFrame.Parent = screenGui

    local mainCorner = Instance.new("UICorner")
    mainCorner.CornerRadius = UDim.new(0, 18)
    mainCorner.Parent = mainFrame

    -- 液態玻璃鏡面折射外框
    local glassStroke = Instance.new("UIStroke")
    glassStroke.Color = Color3.fromRGB(255, 255, 255)
    glassStroke.Transparency = 0.58
    glassStroke.Thickness = 1.4
    glassStroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
    glassStroke.Parent = mainFrame

    local strokeGrad = Instance.new("UIGradient")
    strokeGrad.Rotation = 135
    strokeGrad.Color = ColorSequence.new({
        ColorSequenceKeypoint.new(0.0, Color3.fromRGB(255, 255, 255)),
        ColorSequenceKeypoint.new(0.35, Color3.fromRGB(120, 185, 255)),
        ColorSequenceKeypoint.new(0.7, Color3.fromRGB(90, 110, 150)),
        ColorSequenceKeypoint.new(1.0, Color3.fromRGB(240, 248, 255))
    })
    strokeGrad.Parent = glassStroke

    -- 內部光澤層 (模擬 Liquid Glass 頂部柔光)
    local innerGlow = Instance.new("Frame")
    innerGlow.Size = UDim2.new(1, 0, 1, 0)
    innerGlow.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
    innerGlow.BackgroundTransparency = 0.94
    innerGlow.BorderSizePixel = 0
    innerGlow.ZIndex = 0
    innerGlow.Parent = mainFrame

    local innerGrad = Instance.new("UIGradient")
    innerGrad.Rotation = 90
    innerGrad.Transparency = NumberSequence.new({
        NumberSequenceKeypoint.new(0, 0.0),
        NumberSequenceKeypoint.new(0.25, 0.85),
        NumberSequenceKeypoint.new(1, 1.0)
    })
    innerGrad.Parent = innerGlow

    -- 頂部標題欄 (可拖曳)
    local topBar = Instance.new("Frame")
    topBar.Name = "TopBar"
    topBar.Size = UDim2.new(1, 0, 0, 46)
    topBar.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
    topBar.BackgroundTransparency = 0.95
    topBar.BorderSizePixel = 0
    topBar.Parent = mainFrame

    local titleLabel = Instance.new("TextLabel")
    titleLabel.Size = UDim2.new(0, 320, 1, 0)
    titleLabel.Position = UDim2.new(0, 18, 0, 0)
    titleLabel.BackgroundTransparency = 1
    titleLabel.Text = titleText .. "  <font color='#7CC4FF' size='12'>" .. subtitleText .. "</font>"
    titleLabel.RichText = true
    titleLabel.TextColor3 = Color3.fromRGB(248, 250, 255)
    titleLabel.Font = Enum.Font.GothamBold
    titleLabel.TextSize = 15
    titleLabel.TextXAlignment = Enum.TextXAlignment.Left
    titleLabel.Parent = topBar

    local statusPill = Instance.new("TextLabel")
    statusPill.Name = "StatusPill"
    statusPill.Size = UDim2.new(0, 185, 0, 24)
    statusPill.Position = UDim2.new(1, -265, 0.5, -12)
    statusPill.BackgroundColor3 = Color3.fromRGB(35, 45, 65)
    statusPill.BackgroundTransparency = 0.35
    statusPill.Text = "狀態：待機中"
    statusPill.TextColor3 = Color3.fromRGB(165, 215, 255)
    statusPill.Font = Enum.Font.GothamMedium
    statusPill.TextSize = 11
    statusPill.TextTruncate = Enum.TextTruncate.AtEnd
    statusPill.Parent = topBar
    Instance.new("UICorner", statusPill).CornerRadius = UDim.new(1, 0)

    -- 縮小按鈕 (─)
    local minBtn = Instance.new("TextButton")
    minBtn.Size = UDim2.new(0, 28, 0, 28)
    minBtn.Position = UDim2.new(1, -70, 0.5, -14)
    minBtn.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
    minBtn.BackgroundTransparency = 0.88
    minBtn.Text = "—"
    minBtn.TextColor3 = Color3.fromRGB(240, 245, 255)
    minBtn.Font = Enum.Font.GothamBold
    minBtn.TextSize = 13
    minBtn.Parent = topBar
    Instance.new("UICorner", minBtn).CornerRadius = UDim.new(1, 0)

    -- 關閉按鈕 (✕)
    local closeBtn = Instance.new("TextButton")
    closeBtn.Size = UDim2.new(0, 28, 0, 28)
    closeBtn.Position = UDim2.new(1, -36, 0.5, -14)
    closeBtn.BackgroundColor3 = Color3.fromRGB(235, 75, 85)
    closeBtn.BackgroundTransparency = 0.25
    closeBtn.Text = "✕"
    closeBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
    closeBtn.Font = Enum.Font.GothamBold
    closeBtn.TextSize = 13
    closeBtn.Parent = topBar
    Instance.new("UICorner", closeBtn).CornerRadius = UDim.new(1, 0)

    -- 拖曳功能
    local dragging, dragStart, startPos = false, nil, nil
    table.insert(State.Connections, topBar.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            dragging = true
            dragStart = input.Position
            startPos = mainFrame.Position
        end
    end))
    table.insert(State.Connections, UserInputService.InputChanged:Connect(function(input)
        if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
            local delta = input.Position - dragStart
            mainFrame.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
        end
    end))
    table.insert(State.Connections, UserInputService.InputEnded:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            dragging = false
        end
    end))

    -- 縮小 / 展開切換 (完全同步，無左上角殘留)
    minBtn.MouseButton1Click:Connect(function()
        mainFrame.Visible = false
        miniPill.Visible = true
    end)
    miniPill.MouseButton1Click:Connect(function()
        miniPill.Visible = false
        mainFrame.Visible = true
    end)
    closeBtn.MouseButton1Click:Connect(function()
        if _G.KANLINNIA_CLEANUP then
            _G.KANLINNIA_CLEANUP()
        end
    end)

    -- 左側分頁導覽列
    local sideBar = Instance.new("ScrollingFrame")
    sideBar.Name = "SideBar"
    sideBar.Size = UDim2.new(0, 146, 1, -56)
    sideBar.Position = UDim2.new(0, 10, 0, 50)
    sideBar.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
    sideBar.BackgroundTransparency = 0.96
    sideBar.BorderSizePixel = 0
    sideBar.ScrollBarThickness = 2
    sideBar.CanvasSize = UDim2.new(0, 0, 0, 0)
    sideBar.AutomaticCanvasSize = Enum.AutomaticSize.Y
    sideBar.Parent = mainFrame
    Instance.new("UICorner", sideBar).CornerRadius = UDim.new(0, 12)

    local sideLayout = Instance.new("UIListLayout")
    sideLayout.Padding = UDim.new(0, 5)
    sideLayout.HorizontalAlignment = Enum.HorizontalAlignment.Center
    sideLayout.Parent = sideBar

    local sidePad = Instance.new("UIPadding")
    sidePad.PaddingTop = UDim.new(0, 6)
    sidePad.PaddingBottom = UDim.new(0, 6)
    sidePad.Parent = sideBar

    -- 右側功能內容區
    local contentContainer = Instance.new("Frame")
    contentContainer.Name = "ContentContainer"
    contentContainer.Size = UDim2.new(1, -172, 1, -56)
    contentContainer.Position = UDim2.new(0, 162, 0, 50)
    contentContainer.BackgroundTransparency = 1
    contentContainer.Parent = mainFrame

    -- 右下角浮動通知容器
    local notifyHolder = Instance.new("Frame")
    notifyHolder.Name = "NotifyHolder"
    notifyHolder.Size = UDim2.new(0, 270, 0, 220)
    notifyHolder.Position = UDim2.new(1, -284, 1, -234)
    notifyHolder.BackgroundTransparency = 1
    notifyHolder.Parent = screenGui

    local notifyLayout = Instance.new("UIListLayout")
    notifyLayout.VerticalAlignment = Enum.VerticalAlignment.Bottom
    notifyLayout.Padding = UDim.new(0, 6)
    notifyLayout.Parent = notifyHolder

    local windowObj = {
        ScreenGui = screenGui,
        StatusLabel = statusPill,
        Tabs = {},
        FirstTab = true
    }

    function windowObj:Notify(title, desc, duration)
        task.spawn(function()
            local card = Instance.new("Frame")
            card.Size = UDim2.new(1, 0, 0, 58)
            card.BackgroundColor3 = Color3.fromRGB(18, 24, 34)
            card.BackgroundTransparency = 0.14
            card.BorderSizePixel = 0
            card.Parent = notifyHolder
            Instance.new("UICorner", card).CornerRadius = UDim.new(0, 12)

            local st = Instance.new("UIStroke")
            st.Color = Color3.fromRGB(130, 195, 255)
            st.Transparency = 0.45
            st.Thickness = 1.1
            st.Parent = card

            local tLbl = Instance.new("TextLabel")
            tLbl.Size = UDim2.new(1, -18, 0, 20)
            tLbl.Position = UDim2.new(0, 10, 0, 5)
            tLbl.BackgroundTransparency = 1
            tLbl.Text = title or SCRIPT_NAME
            tLbl.TextColor3 = Color3.fromRGB(140, 205, 255)
            tLbl.Font = Enum.Font.GothamBold
            tLbl.TextSize = 12
            tLbl.TextXAlignment = Enum.TextXAlignment.Left
            tLbl.Parent = card

            local dLbl = Instance.new("TextLabel")
            dLbl.Size = UDim2.new(1, -18, 0, 28)
            dLbl.Position = UDim2.new(0, 10, 0, 24)
            dLbl.BackgroundTransparency = 1
            dLbl.Text = desc or ""
            dLbl.TextColor3 = Color3.fromRGB(238, 242, 250)
            dLbl.Font = Enum.Font.Gotham
            dLbl.TextSize = 11
            dLbl.TextWrapped = true
            dLbl.TextXAlignment = Enum.TextXAlignment.Left
            dLbl.TextYAlignment = Enum.TextYAlignment.Top
            dLbl.Parent = card

            task.wait(duration or 3.2)
            if card and card.Parent then
                TweenService:Create(card, TweenInfo.new(0.25), { BackgroundTransparency = 1 }):Play()
                task.wait(0.26)
                card:Destroy()
            end
        end)
    end

    function windowObj:CreateTab(tabTitle)
        local tabBtn = Instance.new("TextButton")
        tabBtn.Size = UDim2.new(1, -12, 0, 32)
        tabBtn.BackgroundColor3 = Color3.fromRGB(115, 185, 255)
        tabBtn.BackgroundTransparency = 1
        tabBtn.Text = "  " .. tabTitle
        tabBtn.TextColor3 = Color3.fromRGB(185, 198, 220)
        tabBtn.Font = Enum.Font.GothamMedium
        tabBtn.TextSize = 12
        tabBtn.TextXAlignment = Enum.TextXAlignment.Left
        tabBtn.AutoButtonColor = false
        tabBtn.Parent = sideBar
        Instance.new("UICorner", tabBtn).CornerRadius = UDim.new(0, 9)

        local page = Instance.new("ScrollingFrame")
        page.Name = tabTitle
        page.Size = UDim2.new(1, 0, 1, 0)
        page.BackgroundTransparency = 1
        page.BorderSizePixel = 0
        page.ScrollBarThickness = 3
        page.ScrollBarImageColor3 = Color3.fromRGB(130, 195, 255)
        page.CanvasSize = UDim2.new(0, 0, 0, 0)
        page.AutomaticCanvasSize = Enum.AutomaticSize.Y
        page.Visible = false
        page.Parent = contentContainer

        local pageLayout = Instance.new("UIListLayout")
        pageLayout.Padding = UDim.new(0, 7)
        pageLayout.Parent = page

        local pagePad = Instance.new("UIPadding")
        pagePad.PaddingTop = UDim.new(0, 2)
        pagePad.PaddingBottom = UDim.new(0, 10)
        pagePad.PaddingRight = UDim.new(0, 6)
        pagePad.Parent = page

        local function ActivateTab()
            for _, t in ipairs(windowObj.Tabs) do
                t.Page.Visible = false
                t.Btn.BackgroundTransparency = 1
                t.Btn.TextColor3 = Color3.fromRGB(185, 198, 220)
                t.Btn.Font = Enum.Font.GothamMedium
            end
            page.Visible = true
            tabBtn.BackgroundTransparency = 0.78
            tabBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
            tabBtn.Font = Enum.Font.GothamBold
        end

        tabBtn.MouseButton1Click:Connect(ActivateTab)
        table.insert(windowObj.Tabs, { Btn = tabBtn, Page = page })
        if windowObj.FirstTab then
            windowObj.FirstTab = false
            ActivateTab()
        end

        local tabObj = {}

        function tabObj:Section(secTitle)
            local lbl = Instance.new("TextLabel")
            lbl.Size = UDim2.new(1, 0, 0, 22)
            lbl.BackgroundTransparency = 1
            lbl.Text = "  ◈ " .. secTitle
            lbl.TextColor3 = Color3.fromRGB(130, 198, 255)
            lbl.Font = Enum.Font.GothamBold
            lbl.TextSize = 12
            lbl.TextXAlignment = Enum.TextXAlignment.Left
            lbl.Parent = page
        end

        function tabObj:Button(btnText, callback)
            local btn = Instance.new("TextButton")
            btn.Size = UDim2.new(1, 0, 0, 34)
            btn.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
            btn.BackgroundTransparency = 0.91
            btn.Text = "   " .. btnText
            btn.TextColor3 = Color3.fromRGB(242, 246, 255)
            btn.Font = Enum.Font.GothamMedium
            btn.TextSize = 12.5
            btn.TextXAlignment = Enum.TextXAlignment.Left
            btn.AutoButtonColor = false
            btn.Parent = page
            Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 10)

            local st = Instance.new("UIStroke")
            st.Color = Color3.fromRGB(255, 255, 255)
            st.Transparency = 0.82
            st.Thickness = 1
            st.Parent = btn

            btn.MouseEnter:Connect(function()
                TweenService:Create(btn, TweenInfo.new(0.15), { BackgroundTransparency = 0.84 }):Play()
            end)
            btn.MouseLeave:Connect(function()
                TweenService:Create(btn, TweenInfo.new(0.15), { BackgroundTransparency = 0.91 }):Play()
            end)
            btn.MouseButton1Click:Connect(function()
                if callback then task.spawn(callback) end
            end)
            return btn
        end

        function tabObj:Toggle(tglText, configKey, defaultVal, callback)
            local state = (defaultVal == true)
            if configKey then Config[configKey] = state end

            local row = Instance.new("TextButton")
            row.Size = UDim2.new(1, 0, 0, 36)
            row.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
            row.BackgroundTransparency = 0.92
            row.Text = ""
            row.AutoButtonColor = false
            row.Parent = page
            Instance.new("UICorner", row).CornerRadius = UDim.new(0, 10)

            local st = Instance.new("UIStroke")
            st.Color = Color3.fromRGB(255, 255, 255)
            st.Transparency = 0.84
            st.Thickness = 1
            st.Parent = row

            local lbl = Instance.new("TextLabel")
            lbl.Size = UDim2.new(1, -66, 1, 0)
            lbl.Position = UDim2.new(0, 12, 0, 0)
            lbl.BackgroundTransparency = 1
            lbl.Text = tglText
            lbl.TextColor3 = Color3.fromRGB(238, 243, 252)
            lbl.Font = Enum.Font.GothamMedium
            lbl.TextSize = 12.5
            lbl.TextXAlignment = Enum.TextXAlignment.Left
            lbl.Parent = row

            local switchBg = Instance.new("Frame")
            switchBg.Size = UDim2.new(0, 42, 0, 22)
            switchBg.Position = UDim2.new(1, -52, 0.5, -11)
            switchBg.BackgroundColor3 = state and Color3.fromRGB(65, 165, 255) or Color3.fromRGB(55, 62, 78)
            switchBg.BorderSizePixel = 0
            switchBg.Parent = row
            Instance.new("UICorner", switchBg).CornerRadius = UDim.new(1, 0)

            local knob = Instance.new("Frame")
            knob.Size = UDim2.new(0, 16, 0, 16)
            knob.Position = state and UDim2.new(1, -19, 0.5, -8) or UDim2.new(0, 3, 0.5, -8)
            knob.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
            knob.BorderSizePixel = 0
            knob.Parent = switchBg
            Instance.new("UICorner", knob).CornerRadius = UDim.new(1, 0)

            local function SetValue(newVal, triggerCb)
                state = (newVal == true)
                if configKey then Config[configKey] = state end
                TweenService:Create(switchBg, TweenInfo.new(0.18), {
                    BackgroundColor3 = state and Color3.fromRGB(65, 165, 255) or Color3.fromRGB(55, 62, 78)
                }):Play()
                TweenService:Create(knob, TweenInfo.new(0.18, Enum.EasingStyle.Quad), {
                    Position = state and UDim2.new(1, -19, 0.5, -8) or UDim2.new(0, 3, 0.5, -8)
                }):Play()
                if triggerCb and callback then
                    task.spawn(callback, state)
                end
            end

            row.MouseButton1Click:Connect(function()
                SetValue(not state, true)
            end)

            if configKey then
                State.ToggleSetters[configKey] = function(v) SetValue(v, false) end
            end
            return SetValue
        end

        function tabObj:Slider(sldText, minVal, maxVal, defaultVal, configKey, callback)
            local curVal = defaultVal or minVal
            if configKey then Config[configKey] = curVal end

            local box = Instance.new("Frame")
            box.Size = UDim2.new(1, 0, 0, 48)
            box.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
            box.BackgroundTransparency = 0.92
            box.Parent = page
            Instance.new("UICorner", box).CornerRadius = UDim.new(0, 10)

            local lbl = Instance.new("TextLabel")
            lbl.Size = UDim2.new(1, -24, 0, 22)
            lbl.Position = UDim2.new(0, 12, 0, 3)
            lbl.BackgroundTransparency = 1
            lbl.Text = sldText .. " :  " .. tostring(curVal)
            lbl.TextColor3 = Color3.fromRGB(235, 242, 255)
            lbl.Font = Enum.Font.GothamMedium
            lbl.TextSize = 12
            lbl.TextXAlignment = Enum.TextXAlignment.Left
            lbl.Parent = box

            local track = Instance.new("TextButton")
            track.Size = UDim2.new(1, -24, 0, 8)
            track.Position = UDim2.new(0, 12, 0, 30)
            track.BackgroundColor3 = Color3.fromRGB(48, 56, 72)
            track.Text = ""
            track.AutoButtonColor = false
            track.Parent = box
            Instance.new("UICorner", track).CornerRadius = UDim.new(1, 0)

            local fill = Instance.new("Frame")
            local initAlpha = math.clamp((curVal - minVal) / math.max(1, (maxVal - minVal)), 0, 1)
            fill.Size = UDim2.new(initAlpha, 0, 1, 0)
            fill.BackgroundColor3 = Color3.fromRGB(85, 175, 255)
            fill.BorderSizePixel = 0
            fill.Parent = track
            Instance.new("UICorner", fill).CornerRadius = UDim.new(1, 0)

            local sliding = false
            local function UpdateFromInput(input)
                local relX = math.clamp((input.Position.X - track.AbsolutePosition.X) / math.max(1, track.AbsoluteSize.X), 0, 1)
                curVal = math.floor(minVal + (maxVal - minVal) * relX + 0.5)
                fill.Size = UDim2.new(relX, 0, 1, 0)
                lbl.Text = sldText .. " :  " .. tostring(curVal)
                if configKey then Config[configKey] = curVal end
                if callback then callback(curVal) end
            end

            track.InputBegan:Connect(function(input)
                if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
                    sliding = true
                    UpdateFromInput(input)
                end
            end)
            table.insert(State.Connections, UserInputService.InputChanged:Connect(function(input)
                if sliding and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
                    UpdateFromInput(input)
                end
            end))
            table.insert(State.Connections, UserInputService.InputEnded:Connect(function(input)
                if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
                    sliding = false
                end
            end))
        end

        function tabObj:Dropdown(dropText, optionsList, defaultOpt, callback)
            local selected = defaultOpt or (optionsList[1] or "未選擇")
            local expanded = false

            local holder = Instance.new("Frame")
            holder.Size = UDim2.new(1, 0, 0, 36)
            holder.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
            holder.BackgroundTransparency = 0.91
            holder.ClipsDescendants = true
            holder.Parent = page
            Instance.new("UICorner", holder).CornerRadius = UDim.new(0, 10)

            local header = Instance.new("TextButton")
            header.Size = UDim2.new(1, 0, 0, 36)
            header.BackgroundTransparency = 1
            header.Text = "   " .. dropText .. " ： " .. tostring(selected) .. "  ▾"
            header.TextColor3 = Color3.fromRGB(238, 244, 255)
            header.Font = Enum.Font.GothamMedium
            header.TextSize = 12
            header.TextXAlignment = Enum.TextXAlignment.Left
            header.Parent = holder

            local optListFrame = Instance.new("ScrollingFrame")
            optListFrame.Size = UDim2.new(1, -12, 0, 120)
            optListFrame.Position = UDim2.new(0, 6, 0, 38)
            optListFrame.BackgroundColor3 = Color3.fromRGB(16, 20, 28)
            optListFrame.BackgroundTransparency = 0.25
            optListFrame.BorderSizePixel = 0
            optListFrame.ScrollBarThickness = 2
            optListFrame.AutomaticCanvasSize = Enum.AutomaticSize.Y
            optListFrame.CanvasSize = UDim2.new(0, 0, 0, 0)
            optListFrame.Parent = holder
            Instance.new("UICorner", optListFrame).CornerRadius = UDim.new(0, 8)

            local oLayout = Instance.new("UIListLayout")
            oLayout.Padding = UDim.new(0, 3)
            oLayout.Parent = optListFrame

            for _, opt in ipairs(optionsList) do
                local ob = Instance.new("TextButton")
                ob.Size = UDim2.new(1, -6, 0, 26)
                ob.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
                ob.BackgroundTransparency = 0.94
                ob.Text = "  " .. tostring(opt)
                ob.TextColor3 = Color3.fromRGB(220, 232, 250)
                ob.Font = Enum.Font.Gotham
                ob.TextSize = 11.5
                ob.TextXAlignment = Enum.TextXAlignment.Left
                ob.Parent = optListFrame
                Instance.new("UICorner", ob).CornerRadius = UDim.new(0, 6)

                ob.MouseButton1Click:Connect(function()
                    selected = opt
                    expanded = false
                    header.Text = "   " .. dropText .. " ： " .. tostring(selected) .. "  ▾"
                    holder.Size = UDim2.new(1, 0, 0, 36)
                    if callback then task.spawn(callback, opt) end
                end)
            end

            header.MouseButton1Click:Connect(function()
                expanded = not expanded
                holder.Size = expanded and UDim2.new(1, 0, 0, 164) or UDim2.new(1, 0, 0, 36)
            end)
        end

        return tabObj
    end

    return windowObj
end

local UI = LiquidGlass:CreateWindow(SCRIPT_NAME, SCRIPT_VERSION .. " • " .. SeaTag)

local function SetStatus(txt)
    State.StatusText = txt
    if UI and UI.StatusLabel then
        UI.StatusLabel.Text = "狀態：" .. txt
    end
end

--// ==========================================
--// 基礎核心輔助函數 (已逐條審查安全防錯)
--// ==========================================
local function SafeInvoke(...)
    local args = { ... }
    task.spawn(function()
        pcall(function() CommF_:InvokeServer(table.unpack(args)) end)
    end)
end

local function SyncInvoke(...)
    local args = { ... }
    local ok, res = pcall(function() return CommF_:InvokeServer(table.unpack(args)) end)
    return ok, res
end

local function GetHRP()
    local char = LocalPlayer.Character
    return char and char:FindFirstChild("HumanoidRootPart")
end

local function IsAlive(model)
    if not model or not model.Parent then return false end
    if model:FindFirstChildOfClass("ForceField") then return false end
    local hum = model:FindFirstChildOfClass("Humanoid")
    local hrp = model:FindFirstChild("HumanoidRootPart") or model.PrimaryPart or model:FindFirstChildWhichIsA("BasePart")
    return hum ~= nil and hrp ~= nil and hum.Health > 0
end

local function GetModelPart(model)
    if not model then return nil end
    if model:IsA("BasePart") then return model end
    return model:FindFirstChild("HumanoidRootPart") or model:FindFirstChild("Handle") or model.PrimaryPart or model:FindFirstChildWhichIsA("BasePart")
end

local function GetDistance(pos)
    local hrp = GetHRP()
    if not hrp or not pos then return math.huge end
    local targetVec = (typeof(pos) == "CFrame") and pos.Position or pos
    return (hrp.Position - targetVec).Magnitude
end

local function TouchPart(targetPart)
    local hrp = GetHRP()
    if not hrp or not targetPart or not targetPart:IsA("BasePart") then return end
    hrp.CFrame = targetPart.CFrame
    if type(firetouchinterest) == "function" then
        pcall(function()
            firetouchinterest(hrp, targetPart, 0)
            task.wait(0.03)
            firetouchinterest(hrp, targetPart, 1)
        end)
    end
end

local function InteractNearby(radius)
    local hrp = GetHRP()
    if not hrp then return end
    for _, obj in ipairs(Workspace:GetDescendants()) do
        if obj:IsA("ProximityPrompt") and type(fireproximityprompt) == "function" then
            local p = obj.Parent
            local part = p and (p:IsA("BasePart") and p or (p:IsA("Model") and GetModelPart(p)))
            if part and (part.Position - hrp.Position).Magnitude <= radius then
                pcall(fireproximityprompt, obj)
            end
        elseif obj:IsA("ClickDetector") and type(fireclickdetector) == "function" then
            local p = obj.Parent
            local part = p and (p:IsA("BasePart") and p or (p:IsA("Model") and GetModelPart(p)))
            if part and (part.Position - hrp.Position).Magnitude <= radius then
                pcall(fireclickdetector, obj)
            end
        end
    end
end

local function SetAntiGravity(enable)
    local char = LocalPlayer.Character
    local hrp = char and char:FindFirstChild("HumanoidRootPart")
    if not hrp then return end
    local bv = hrp:FindFirstChild("KANLINNIA_AntiGrav")
    if enable then
        if not bv then
            bv = Instance.new("BodyVelocity")
            bv.Name = "KANLINNIA_AntiGrav"
            bv.MaxForce = Vector3.new(100000, 100000, 100000)
            bv.Velocity = Vector3.zero
            bv.Parent = hrp
        end
        for _, part in ipairs(char:GetDescendants()) do
            if part:IsA("BasePart") and part.CanCollide then
                part.CanCollide = false
            end
        end
    else
        if bv then bv:Destroy() end
    end
end

local function StopTween()
    if State.ActiveTween then
        pcall(function() State.ActiveTween:Cancel() end)
        State.ActiveTween = nil
    end
    State.LastTweenTarget = nil
    State.Teleporting = false
    SetAntiGravity(false)
    local hrp = GetHRP()
    if hrp then
        hrp.AssemblyLinearVelocity = Vector3.zero
        hrp.AssemblyAngularVelocity = Vector3.zero
    end
end

local function SetToggle(key, val)
    Config[key] = val
    if State.ToggleSetters[key] then
        pcall(State.ToggleSetters[key], val)
    end
end

local function StopAllAutomation()
    local keepOn = {
        AutoPunch = true, FastAttack = true, AutoSkill = true,
        SkillZ = true, SkillX = true, SkillC = true,
        AutoHaki = true, BringMob = true, AutoBuyBait = true
    }
    for k, v in pairs(Config) do
        if type(v) == "boolean" and not keepOn[k] then
            SetToggle(k, false)
        end
    end
    StopTween()
    SetStatus("已緊急停止全部自動化")
    UI:Notify(SCRIPT_NAME, "已關閉所有自動農怪、副本與駕船！", 3)
end

--// ==========================================
--// 背景自動環境探測器 (自動學習伺服器真實物件)
--// ==========================================
local function RunBackgroundAutoCalibration()
    pcall(function()
        for _, r in ipairs(Remotes:GetChildren()) do
            State.LearnedRemotes[r.Name] = r.ClassName
        end
        local npcs = Workspace:FindFirstChild("NPCs")
        if npcs then
            for _, npc in ipairs(npcs:GetChildren()) do
                local part = GetModelPart(npc)
                if part then
                    State.LearnedNPCs[npc.Name] = part.Position
                end
            end
        end
    end)
end
task.spawn(RunBackgroundAutoCalibration)

local function ExportAutoCollectedDiagnostics()
    RunBackgroundAutoCalibration()
    local lines = {
        "=== " .. SCRIPT_NAME .. " " .. SCRIPT_VERSION .. " 自動收集環境資料 ===",
        "海域: " .. SeaTag .. " | PlaceId: " .. tostring(placeId),
        "--- 已自動學習到的 NPC 座標 ---"
    }
    for name, pos in pairs(State.LearnedNPCs) do
        table.insert(lines, string.format("%s = Vector3.new(%.1f, %.1f, %.1f)", name, pos.X, pos.Y, pos.Z))
    end
    table.insert(lines, "--- 已偵測到的 Remotes ---")
    for rName, rClass in pairs(State.LearnedRemotes) do
        table.insert(lines, rName .. " (" .. rClass .. ")")
    end
    local report = table.concat(lines, "\n")
    if type(setclipboard) == "function" then
        pcall(setclipboard, report)
        UI:Notify(SCRIPT_NAME, "已自動收集 NPC 與 Remote 並複製到剪貼簿！", 5)
    else
        warn(report)
        UI:Notify(SCRIPT_NAME, "已輸出診斷資料至 F9 控制台！", 4)
    end
end

--// ==========================================
--// 傳送門與飛行引擎
--// ==========================================
local function FindNearestPortal(targetPos)
    local portals = {}
    if Sea3 then
        portals = {
            Vector3.new(-5058.77, 314.51, -3155.88),
            Vector3.new(5756.83, 610.42, -253.92),
            Vector3.new(-12463.87, 374.91, -7523.77),
            Vector3.new(28282.57, 14896.85, 105.10)
        }
    elseif Sea2 then
        portals = {
            Vector3.new(-288.46, 306.13, 597.99),
            Vector3.new(2284.91, 15.15, 905.48),
            Vector3.new(923.21, 126.97, 32852.83),
            Vector3.new(-6508.55, 89.03, -132.83)
        }
    elseif Sea1 then
        portals = {
            Vector3.new(-7894.62, 5545.49, -380.24),
            Vector3.new(-4607.82, 872.54, -1667.55),
            Vector3.new(61163.85, 11.75, 1819.78),
            Vector3.new(3876.28, 35.10, -1939.32)
        }
    end
    local hrp = GetHRP()
    if not hrp or #portals == 0 then return nil end
    local curDist = (hrp.Position - targetPos).Magnitude
    local best, bestDist = nil, math.huge
    for _, p in ipairs(portals) do
        local d = (p - targetPos).Magnitude
        if d < bestDist then bestDist = d best = p end
    end
    if best and (bestDist + 300 < curDist) then return best end
    return nil
end

local function TweenTo(targetCFrame, customSpeed)
    local hrp = GetHRP()
    if not hrp or not targetCFrame then return end
    local char = LocalPlayer.Character
    local hum = char and char:FindFirstChildOfClass("Humanoid")
    if hum and hum.Health <= 0 then return end
    if hum and hum.Sit then hum.Sit = false end

    local targetPos = targetCFrame.Position
    if targetPos.Y < -500 or targetPos.Magnitude > 120000 then return end

    local dist = (hrp.Position - targetPos).Magnitude
    SetAntiGravity(true)

    if dist <= 18 then
        if State.ActiveTween then pcall(function() State.ActiveTween:Cancel() end) State.ActiveTween = nil end
        hrp.CFrame = targetCFrame
        hrp.AssemblyLinearVelocity = Vector3.zero
        return
    end

    if not State.Teleporting and dist > 1600 then
        local portal = FindNearestPortal(targetPos)
        if portal then
            State.Teleporting = true
            if State.ActiveTween then pcall(function() State.ActiveTween:Cancel() end) State.ActiveTween = nil end
            SafeInvoke("requestEntrance", portal)
            task.delay(1.0, function() State.Teleporting = false end)
            return
        end
    end

    local now = tick()
    if State.ActiveTween and State.LastTweenTarget and (State.LastTweenTarget - targetPos).Magnitude < 5 and (now - State.LastTweenTick) < 0.25 then
        return
    end
    if State.ActiveTween then pcall(function() State.ActiveTween:Cancel() end) end

    local speed = math.clamp(tonumber(customSpeed) or tonumber(Config.TweenSpeed) or 300, 60, 450)
    local duration = math.max(0.05, dist / speed)
    State.LastTweenTarget = targetPos
    State.LastTweenTick = now

    local tween = TweenService:Create(hrp, TweenInfo.new(duration, Enum.EasingStyle.Linear), { CFrame = targetCFrame })
    State.ActiveTween = tween
    tween.Completed:Connect(function()
        if State.ActiveTween == tween then
            State.ActiveTween = nil
            State.LastTweenTarget = nil
        end
    end)
    tween:Play()
end

--// ==========================================
--// 戰鬥系統 (極速連擊 + 聚怪 + 殘血保命)
--// ==========================================
local function ScanCombatHooks()
    if type(getgc) == "function" then
        pcall(function()
            for _, obj in ipairs(getgc(true)) do
                if type(obj) == "table" and rawget(obj, "activeController") and type(rawget(obj, "activeController")) == "table" then
                    State.GCCombatController = rawget(obj, "activeController")
                elseif type(obj) == "table" and rawget(obj, "blades") and rawget(obj, "hitboxMagnitude") then
                    State.GCCombatController = obj
                elseif type(obj) == "function" and type(getinfo) == "function" then
                    local info = getinfo(obj)
                    if info and info.name == "SendHitsToServer" then State.GCSendHits = obj end
                end
            end
        end)
    end
end
ScanCombatHooks()

local function ResolveHitSessionID()
    if State.CachedSessionID and #State.CachedSessionID >= 8 then return State.CachedSessionID end
    local userSlice = tostring(LocalPlayer.UserId):sub(2, 4)
    local rawThread = tostring(coroutine.running())
    local hexPart = rawThread:match("0x([0-9a-fA-F]+)") or ""
    local suffix = (#hexPart >= 5) and hexPart:sub(-5) or tostring(math.random(10000, 99999))
    State.CachedSessionID = userSlice .. suffix
    return State.CachedSessionID
end

local lastHakiTick, lastAttackTick, lastSkillTick, lastBringTick = 0, 0, 0, 0
local skillRotateIdx, fruitComboIdx = 0, 0
local vimService = nil
pcall(function() vimService = game:GetService("VirtualInputManager") end)

local function PressKey(keyCodeEnum, hexCode)
    if vimService then
        pcall(function()
            vimService:SendKeyEvent(true, keyCodeEnum, false, game)
            task.delay(0.06, function() pcall(function() vimService:SendKeyEvent(false, keyCodeEnum, false, game) end) end)
        end)
    elseif type(keypress) == "function" and type(keyrelease) == "function" then
        pcall(function()
            keypress(hexCode)
            task.delay(0.06, function() pcall(keyrelease, hexCode) end)
        end)
    end
end

local function EquipWeapon(overrideType)
    local char = LocalPlayer.Character
    local backpack = LocalPlayer.Backpack
    if not char or not backpack then return nil end
    local targetType = overrideType or Config.WeaponTool or "Melee"
    local equipped = char:FindFirstChildOfClass("Tool")
    if equipped and equipped.ToolTip == targetType then return equipped end
    local hum = char:FindFirstChildOfClass("Humanoid")
    for _, tool in ipairs(backpack:GetChildren()) do
        if tool:IsA("Tool") and tool.ToolTip == targetType then
            if hum then hum:EquipTool(tool) end
            return tool
        end
    end
    return equipped
end

local function BringMobs(anchorEnemy, anchorCFrame)
    if not Config.BringMob or not anchorEnemy or not anchorCFrame then return end
    if tick() - lastBringTick < 0.12 then return end
    lastBringTick = tick()
    if type(sethiddenproperty) == "function" then
        pcall(sethiddenproperty, LocalPlayer, "SimulationRadius", math.huge)
        pcall(sethiddenproperty, LocalPlayer, "MaxSimulationRadius", math.huge)
    end
    local radius = tonumber(Config.BringRadius) or 350
    local anchorPos = anchorCFrame.Position
    for _, enemy in ipairs(EnemiesFolder:GetChildren()) do
        if enemy ~= anchorEnemy and enemy.Name == anchorEnemy.Name and IsAlive(enemy) then
            if not table.find({ "Shark", "Piranha", "Terrorshark", "Sea Beast" }, enemy.Name) then
                local eHrp = GetModelPart(enemy)
                if eHrp and (eHrp.Position - anchorPos).Magnitude <= radius then
                    eHrp.CanCollide = false
                    eHrp.CFrame = anchorCFrame
                    eHrp.AssemblyLinearVelocity = Vector3.zero
                end
            end
        end
    end
end

local function PerformCombatAttack(targetEnemy, overrideWeaponType, customYOffset)
    local char = LocalPlayer.Character
    local hrp = GetHRP()
    local hum = char and char:FindFirstChildOfClass("Humanoid")
    if not char or not hrp or not hum or not IsAlive(targetEnemy) then return end

    -- 殘血保命升空回血 (Auto Safe Mode)
    if Config.AutoSafeMode and hum.MaxHealth > 0 then
        local hpPct = (hum.Health / hum.MaxHealth) * 100
        if hpPct <= Config.SafeHealthPct then
            SetStatus(string.format("残血保命升空回血中 (%.0f%%)", hpPct))
            TweenTo(hrp.CFrame + Vector3.new(0, 120, 0), 380)
            return
        end
    end

    local tool = EquipWeapon(overrideWeaponType)
    if Config.AutoHaki and not char:FindFirstChild("HasBuso") and (tick() - lastHakiTick >= 2.5) then
        lastHakiTick = tick()
        SafeInvoke("Buso")
    end

    local eHrp = GetModelPart(targetEnemy)
    if not eHrp then return end

    BringMobs(targetEnemy, eHrp.CFrame)
    local distOffset = tonumber(Config.FarmDistance) or 6
    local yOffset = customYOffset or 1.2
    local standPos = (eHrp.CFrame * CFrame.new(0, yOffset, distOffset)).Position
    TweenTo(CFrame.new(standPos, Vector3.new(eHrp.Position.X, standPos.Y, eHrp.Position.Z)))

    if (hrp.Position - eHrp.Position).Magnitude > 32 then return end
    hrp.CFrame = CFrame.new(hrp.Position, Vector3.new(eHrp.Position.X, hrp.Position.Y, eHrp.Position.Z))
    if not tool then return end

    local now = tick()
    local attackInterval = Config.FastAttack and 0.085 or 0.22
    if Config.AutoPunch and (now - lastAttackTick >= attackInterval) then
        lastAttackTick = now
        pcall(function() tool:Activate() end)
        local ctrl = State.GCCombatController
        if ctrl then
            pcall(function()
                ctrl.hitboxMagnitude = 75
                ctrl.timeToNextAttack = 0
                ctrl.attacking = false
                if ctrl.increment then ctrl.increment = (ctrl.increment % 3) + 1 end
                if type(ctrl.attack) == "function" then ctrl:attack() end
            end)
        end
        local tip = tool.ToolTip
        if tip == "Blox Fruit" and tool:FindFirstChild("LeftClickRemote") then
            fruitComboIdx = (fruitComboIdx % 4) + 1
            pcall(function() tool.LeftClickRemote:FireServer((eHrp.Position - hrp.Position).Unit, fruitComboIdx) end)
        elseif tip == "Melee" or tip == "Sword" or tip == "Blox Fruit" then
            local primaryPart = targetEnemy:FindFirstChild("Head") or eHrp
            local extraHits = {}
            for _, enemy in ipairs(EnemiesFolder:GetChildren()) do
                if enemy ~= targetEnemy and IsAlive(enemy) then
                    local otherPart = enemy:FindFirstChild("Head") or GetModelPart(enemy)
                    if otherPart and (otherPart.Position - hrp.Position).Magnitude <= 50 then
                        table.insert(extraHits, { enemy, otherPart })
                    end
                end
            end
            if type(State.GCSendHits) == "function" then
                pcall(function()
                    RegisterAttack:FireServer(0)
                    State.GCSendHits(primaryPart, extraHits)
                end)
            else
                pcall(function()
                    RegisterAttack:FireServer(0)
                    RegisterHit:FireServer(primaryPart, extraHits, ResolveHitSessionID())
                end)
            end
        end
    end

    if Config.AutoSkill and (now - lastSkillTick >= 0.75) then
        lastSkillTick = now
        local pool = {}
        if Config.SkillZ then table.insert(pool, { Enum.KeyCode.Z, 0x5A }) end
        if Config.SkillX then table.insert(pool, { Enum.KeyCode.X, 0x58 }) end
        if Config.SkillC then table.insert(pool, { Enum.KeyCode.C, 0x43 }) end
        if #pool > 0 then
            skillRotateIdx = (skillRotateIdx % #pool) + 1
            local chosen = pool[skillRotateIdx]
            if Camera then pcall(function() Camera.CFrame = CFrame.new(Camera.CFrame.Position, eHrp.Position) end) end
            PressKey(chosen[1], chosen[2])
        end
    end
end

--// ==========================================
--// 重寫：雙軌推進自動駕船出海系統 (保證開得出去)
--// ==========================================
local function FindAnySeaEventTarget()
    for _, enemy in ipairs(EnemiesFolder:GetChildren()) do
        if IsAlive(enemy) then
            local n = enemy.Name
            if n == "Shark" or n == "Piranha" or n == "Terrorshark" or n == "Fish Crew Member" or n == "Fish Crew Captain" or n == "Pirate Brigade" or n == "Pirate Grand Brigade" then
                return enemy, 15
            end
        end
    end
    local seaBeasts = Workspace:FindFirstChild("SeaBeasts")
    if seaBeasts then
        for _, sb in ipairs(seaBeasts:GetChildren()) do
            if GetModelPart(sb) then return sb, 26 end
        end
    end
    return nil, nil
end

local function FindMyOwnedBoat()
    local folder = Workspace:FindFirstChild("Boats")
    if not folder then return nil end
    for _, boat in ipairs(folder:GetChildren()) do
        local owner = boat:FindFirstChild("Owner")
        if owner and (tostring(owner.Value) == LocalPlayer.Name or tostring(owner.Value) == tostring(LocalPlayer.UserId)) then
            return boat
        end
    end
    return nil
end

-- 自動尋找最近的 Boat Dealer NPC 座標
local function GetNearestBoatDealerCFrame()
    RunBackgroundAutoCalibration()
    local hrp = GetHRP()
    local bestPos, minD = nil, math.huge
    for name, pos in pairs(State.LearnedNPCs) do
        if name:find("Boat Dealer") or name:find("Luxury Boat") then
            local d = hrp and (pos - hrp.Position).Magnitude or 0
            if d < minD then
                minD = d
                bestPos = CFrame.new(pos)
            end
        end
    end
    if bestPos then return bestPos end
    if Sea3 then return CFrame.new(-16202.0, 12.0, 439.5) end
    if Sea2 then return CFrame.new(-4914.0, 12.0, -2518.0) end
    return CFrame.new(-1141.0, 12.0, 3831.0)
end

local lastBoatActionTick = 0
local boatSteerConnection = nil

local function StopBoatNavigation()
    if boatSteerConnection then
        pcall(function() boatSteerConnection:Disconnect() end)
        boatSteerConnection = nil
    end
end

local function RunAutoSailAndSeaFarm()
    local seaTarget, yOff = FindAnySeaEventTarget()
    if seaTarget then
        StopBoatNavigation()
        SetStatus("討伐海上事件：" .. seaTarget.Name)
        PerformCombatAttack(seaTarget, nil, yOff)
        return
    end
    if not Config.AutoSailSea then
        StopBoatNavigation()
        return
    end

    local hrp = GetHRP()
    local char = LocalPlayer.Character
    local hum = char and char:FindFirstChildOfClass("Humanoid")
    if not hrp or not hum then return end

    local myBoat = FindMyOwnedBoat()
    if not myBoat then
        StopBoatNavigation()
        SetStatus("前往港口購買船隻 (" .. Config.SelectBoat .. ")")
        local dealerPos = GetNearestBoatDealerCFrame()
        if GetDistance(dealerPos) > 22 then
            TweenTo(dealerPos)
        else
            StopTween()
            SetAntiGravity(true)
            if tick() - lastBoatActionTick >= 1.6 then
                lastBoatActionTick = tick()
                InteractNearby(35)
                SafeInvoke("BuyBoat", Config.SelectBoat)
            end
        end
        return
    end

    local seat = myBoat:FindFirstChildWhichIsA("VehicleSeat", true)
    if not seat then return end

    if hum.SeatPart ~= seat then
        StopBoatNavigation()
        SetStatus("飛向船隻並坐上駕駛座")
        if GetDistance(seat.CFrame) > 14 then
            TweenTo(seat.CFrame * CFrame.new(0, 5, 0))
        else
            StopTween()
            hrp.CFrame = seat.CFrame * CFrame.new(0, 1.8, 0)
            pcall(function() seat:Sit(hum) end)
        end
        return
    end

    -- 已坐在駕駛座：啟動 Heartbeat 高頻物理 + CFrame 雙向推進引擎
    StopTween()
    SetAntiGravity(false)
    SetStatus("全速駕船向外海巡航中 (速度: " .. tostring(Config.BoatSpeed) .. ")")

    if not boatSteerConnection then
        boatSteerConnection = RunService.Heartbeat:Connect(function(dt)
            if not Config.AutoSailSea or not State.Running then
                StopBoatNavigation()
                return
            end
            local b = FindMyOwnedBoat()
            local s = b and b:FindFirstChildWhichIsA("VehicleSeat", true)
            local c = LocalPlayer.Character
            local h = c and c:FindFirstChildOfClass("Humanoid")
            if not b or not s or not h or h.SeatPart ~= s then
                StopBoatNavigation()
                return
            end

            -- 解除船體可能殘留的 Anchored 或物理鎖死
            for _, part in ipairs(b:GetDescendants()) do
                if part:IsA("BasePart") then
                    part.Anchored = false
                end
            end

            -- 計算外海深水目標方向 (遠離島嶼中心)
            local deepGoal = Sea3 and Vector3.new(-38000, s.Position.Y, 26000) or (Sea2 and Vector3.new(-19500, s.Position.Y, 19500) or Vector3.new(26000, s.Position.Y, 26000))
            local flatVec = Vector3.new(deepGoal.X - s.Position.X, 0, deepGoal.Z - s.Position.Z)
            if flatVec.Magnitude < 300 then
                deepGoal = Vector3.new(-deepGoal.X, s.Position.Y, -deepGoal.Z)
                flatVec = Vector3.new(deepGoal.X - s.Position.X, 0, deepGoal.Z - s.Position.Z)
            end
            local dir = flatVec.Unit
            local spd = math.clamp(tonumber(Config.BoatSpeed) or 240, 80, 380)

            -- 雙軌推進：同時設定線速度與平滑 CFrame 步進，徹底解決船卡原地不動
            local targetWaterY = math.max(s.Position.Y, 4.5)
            local nextPos = Vector3.new(s.Position.X + dir.X * spd * dt, targetWaterY, s.Position.Z + dir.Z * spd * dt)
            s.AssemblyLinearVelocity = Vector3.new(dir.X * spd, 0, dir.Z * spd)
            s.AssemblyAngularVelocity = Vector3.zero
            s.CFrame = CFrame.new(nextPos, nextPos + dir)
        end)
    end
end

--// ==========================================
--// 重寫：高相容 BillboardGui + Highlight 雙引擎 ESP 透視
--// (低畫質也能隔牆清楚看到名稱與距離)
--// ==========================================
local ESPFolder = Instance.new("Folder")
ESPFolder.Name = "KANLINNIA_ESP_BILLBOARDS"
ESPFolder.Parent = UI.ScreenGui

local ActiveESPMap = {}

local function UpsertBillboardESP(targetKey, adorneePart, displayText, accentColor)
    if not adorneePart or not adorneePart.Parent then return end
    local hrp = GetHRP()
    local dist = hrp and math.floor((adorneePart.Position - hrp.Position).Magnitude) or 0

    local rec = ActiveESPMap[targetKey]
    if not rec or not rec.Gui or not rec.Gui.Parent then
        local bb = Instance.new("BillboardGui")
        bb.Name = "LG_ESP"
        bb.Adornee = adorneePart
        bb.Size = UDim2.new(0, 180, 0, 34)
        bb.StudsOffset = Vector3.new(0, 2.5, 0)
        bb.AlwaysOnTop = true
        bb.MaxDistance = 50000
        bb.Parent = ESPFolder

        local bg = Instance.new("Frame")
        bg.Size = UDim2.new(1, 0, 1, 0)
        bg.BackgroundColor3 = Color3.fromRGB(14, 18, 26)
        bg.BackgroundTransparency = 0.25
        bg.Parent = bb
        Instance.new("UICorner", bg).CornerRadius = UDim.new(1, 0)

        local st = Instance.new("UIStroke")
        st.Color = accentColor
        st.Thickness = 1.2
        st.Parent = bg

        local lbl = Instance.new("TextLabel")
        lbl.Size = UDim2.new(1, -12, 1, 0)
        lbl.Position = UDim2.new(0, 6, 0, 0)
        lbl.BackgroundTransparency = 1
        lbl.Font = Enum.Font.GothamBold
        lbl.TextSize = 11.5
        lbl.TextColor3 = accentColor
        lbl.Parent = bg

        rec = { Gui = bb, Label = lbl, Adornee = adorneePart }
        ActiveESPMap[targetKey] = rec
    end

    rec.Gui.Adornee = adorneePart
    rec.Label.Text = string.format("%s [%dm]", displayText, dist)
end

local function PruneStaleESP(validKeys)
    for k, rec in pairs(ActiveESPMap) do
        if not validKeys[k] or not rec.Adornee or not rec.Adornee.Parent then
            if rec.Gui then rec.Gui:Destroy() end
            ActiveESPMap[k] = nil
        end
    end
end

--// ==========================================
--// 任務資料庫與常用功能邏輯
--// ==========================================
local function GetActiveQuestText()
    local mainGui = PlayerGui:FindFirstChild("Main")
    if not mainGui then return nil end
    local questFrame = mainGui:FindFirstChild("Quest")
    if questFrame and questFrame.Visible then
        for _, desc in ipairs(questFrame:GetDescendants()) do
            if desc:IsA("TextLabel") and desc.Visible and desc.Text ~= "" and (desc.Text:find("/") or desc.Text:find("Defeat")) then
                return desc.Text
            end
        end
    end
    return nil
end

local function FindEnemyByNames(nameList, maxRange)
    local hrp = GetHRP()
    if not hrp then return nil end
    local minDist = maxRange or math.huge
    local lookup = {}
    for _, n in ipairs(nameList) do lookup[n] = true lookup[n:lower()] = true end
    local best = nil
    for _, enemy in ipairs(EnemiesFolder:GetChildren()) do
        if IsAlive(enemy) then
            local clean = enemy.Name:match("^(.-)%s*%[") or enemy.Name
            if lookup[clean] or lookup[enemy.Name] or lookup[clean:lower()] then
                local part = GetModelPart(enemy)
                if part then
                    local d = (part.Position - hrp.Position).Magnitude
                    if d < minDist then minDist = d best = enemy end
                end
            end
        end
    end
    return best
end

local function GetSpawnPoints(mobName, fallbackCFrame)
    local list = {}
    local spawnsFolder = WorldOrigin:FindFirstChild("EnemySpawns")
    if spawnsFolder then
        for _, sp in ipairs(spawnsFolder:GetChildren()) do
            local clean = sp.Name:match("^(.-)%s*%[") or sp.Name
            if (clean == mobName or sp.Name:find(mobName, 1, true)) and sp:IsA("BasePart") then
                table.insert(list, sp.CFrame)
            end
        end
    end
    if #list == 0 and fallbackCFrame then table.insert(list, fallbackCFrame) end
    return list
end

local QuestDatabase = {
    { min = 1, max = 9, quest = "BanditQuest1", idx = 1, mob = "Bandit", npc = CFrame.new(1059.99, 16.92, 1549.28), spawn = CFrame.new(1145, 17, 1634) },
    { min = 10, max = 14, quest = "JungleQuest", idx = 1, mob = "Monkey", npc = CFrame.new(-1598.08, 35.55, 153.37), spawn = CFrame.new(-1448, 67, 11) },
    { min = 15, max = 29, quest = "JungleQuest", idx = 2, mob = "Gorilla", npc = CFrame.new(-1598.08, 35.55, 153.37), spawn = CFrame.new(-1129, 40, -525) },
    { min = 30, max = 39, quest = "BuggyQuest1", idx = 1, mob = "Pirate", npc = CFrame.new(-1141.07, 4.10, 3831.54), spawn = CFrame.new(-1103, 13, 3896) },
    { min = 40, max = 59, quest = "BuggyQuest1", idx = 2, mob = "Brute", npc = CFrame.new(-1141.07, 4.10, 3831.54), spawn = CFrame.new(-1140, 14, 4322) },
    { min = 60, max = 74, quest = "DesertQuest", idx = 1, mob = "Desert Bandit", npc = CFrame.new(894.48, 5.14, 4392.43), spawn = CFrame.new(924, 6, 4481) },
    { min = 75, max = 89, quest = "DesertQuest", idx = 2, mob = "Desert Officer", npc = CFrame.new(894.48, 5.14, 4392.43), spawn = CFrame.new(1608, 8, 4371) },
    { min = 90, max = 99, quest = "SnowQuest", idx = 1, mob = "Snow Bandit", npc = CFrame.new(1389.74, 88.15, -1298.90), spawn = CFrame.new(1354, 87, -1393) },
    { min = 100, max = 119, quest = "SnowQuest", idx = 2, mob = "Snowman", npc = CFrame.new(1389.74, 88.15, -1298.90), spawn = CFrame.new(1201, 144, -1550) },
    { min = 120, max = 149, quest = "MarineQuest2", idx = 1, mob = "Chief Petty Officer", npc = CFrame.new(-5039.58, 27.35, 4324.68), spawn = CFrame.new(-4881, 22, 4273) },
    { min = 150, max = 174, quest = "SkyQuest", idx = 1, mob = "Sky Bandit", npc = CFrame.new(-4839.53, 716.36, -2619.44), spawn = CFrame.new(-4953, 295, -2899) },
    { min = 175, max = 189, quest = "SkyQuest", idx = 2, mob = "Dark Master", npc = CFrame.new(-4839.53, 716.36, -2619.44), spawn = CFrame.new(-5259, 391, -2229) },
    { min = 190, max = 209, quest = "PrisonerQuest", idx = 1, mob = "Prisoner", npc = CFrame.new(5308.93, 1.65, 475.12), spawn = CFrame.new(5098, -0.3, 474) },
    { min = 210, max = 249, quest = "PrisonerQuest", idx = 2, mob = "Dangerous Prisoner", npc = CFrame.new(5308.93, 1.65, 475.12), spawn = CFrame.new(5654, 15, 866) },
    { min = 250, max = 274, quest = "ColosseumQuest", idx = 1, mob = "Toga Warrior", npc = CFrame.new(-1580.04, 6.35, -2986.47), spawn = CFrame.new(-1820, 51, -2740) },
    { min = 275, max = 299, quest = "ColosseumQuest", idx = 2, mob = "Gladiator", npc = CFrame.new(-1580.04, 6.35, -2986.47), spawn = CFrame.new(-1292, 56, -3339) },
    { min = 300, max = 324, quest = "MagmaQuest", idx = 1, mob = "Military Soldier", npc = CFrame.new(-5313.37, 10.95, 8515.29), spawn = CFrame.new(-5411, 11, 8454) },
    { min = 325, max = 374, quest = "MagmaQuest", idx = 2, mob = "Military Spy", npc = CFrame.new(-5313.37, 10.95, 8515.29), spawn = CFrame.new(-5802, 86, 8828) },
    { min = 375, max = 399, quest = "FishmanQuest", idx = 1, mob = "Fishman Warrior", npc = CFrame.new(61122.65, 18.49, 1569.39), spawn = CFrame.new(60878, 18, 1543) },
    { min = 400, max = 449, quest = "FishmanQuest", idx = 2, mob = "Fishman Commando", npc = CFrame.new(61122.65, 18.49, 1569.39), spawn = CFrame.new(61922, 18, 1493) },
    { min = 450, max = 474, quest = "SkyExp1Quest", idx = 1, mob = "God's Guard", npc = CFrame.new(-4721.88, 843.87, -1949.96), spawn = CFrame.new(-4710, 845, -1927) },
    { min = 475, max = 524, quest = "SkyExp1Quest", idx = 2, mob = "Shanda", npc = CFrame.new(-7859.09, 5544.19, -381.47), spawn = CFrame.new(-7678, 5566, -497) },
    { min = 525, max = 549, quest = "SkyExp2Quest", idx = 1, mob = "Royal Squad", npc = CFrame.new(-7906.81, 5634.66, -1411.99), spawn = CFrame.new(-7624, 5658, -1467) },
    { min = 550, max = 624, quest = "SkyExp2Quest", idx = 2, mob = "Royal Soldier", npc = CFrame.new(-7906.81, 5634.66, -1411.99), spawn = CFrame.new(-7836, 5645, -1790) },
    { min = 625, max = 649, quest = "FountainQuest", idx = 1, mob = "Galley Pirate", npc = CFrame.new(5259.81, 37.35, 4050.02), spawn = CFrame.new(5551, 78, 3930) },
    { min = 650, max = 699, quest = "FountainQuest", idx = 2, mob = "Galley Captain", npc = CFrame.new(5259.81, 37.35, 4050.02), spawn = CFrame.new(5441, 78, 4950) },
    { min = 700, max = 724, quest = "Area1Quest", idx = 1, mob = "Raider", npc = CFrame.new(-429.54, 71.76, 1836.18), spawn = CFrame.new(-728, 52, 2345) },
    { min = 725, max = 774, quest = "Area1Quest", idx = 2, mob = "Mercenary", npc = CFrame.new(-429.54, 71.76, 1836.18), spawn = CFrame.new(-1004, 80, 1424) },
    { min = 775, max = 799, quest = "Area2Quest", idx = 1, mob = "Swan Pirate", npc = CFrame.new(638.43, 71.76, 918.28), spawn = CFrame.new(1068, 137, 1322) },
    { min = 800, max = 874, quest = "Area2Quest", idx = 3, mob = "Factory Staff", npc = CFrame.new(632.69, 73.10, 918.66), spawn = CFrame.new(73, 81, -27) },
    { min = 875, max = 899, quest = "MarineQuest3", idx = 1, mob = "Marine Lieutenant", npc = CFrame.new(-2440.79, 71.71, -3216.06), spawn = CFrame.new(-2821, 75, -3070) },
    { min = 900, max = 949, quest = "MarineQuest3", idx = 2, mob = "Marine Captain", npc = CFrame.new(-2440.79, 71.71, -3216.06), spawn = CFrame.new(-1861, 80, -3254) },
    { min = 950, max = 974, quest = "ZombieQuest", idx = 1, mob = "Zombie", npc = CFrame.new(-5497.06, 47.59, -795.23), spawn = CFrame.new(-5657, 78, -928) },
    { min = 975, max = 999, quest = "ZombieQuest", idx = 2, mob = "Vampire", npc = CFrame.new(-5497.06, 47.59, -795.23), spawn = CFrame.new(-6037, 32, -1340) },
    { min = 1000, max = 1049, quest = "SnowMountainQuest", idx = 1, mob = "Snow Trooper", npc = CFrame.new(609.85, 400.11, -5372.25), spawn = CFrame.new(549, 427, -5563) },
    { min = 1050, max = 1099, quest = "SnowMountainQuest", idx = 2, mob = "Winter Warrior", npc = CFrame.new(609.85, 400.11, -5372.25), spawn = CFrame.new(1142, 475, -5199) },
    { min = 1100, max = 1124, quest = "IceSideQuest", idx = 1, mob = "Lab Subordinate", npc = CFrame.new(-6064.06, 15.24, -4902.97), spawn = CFrame.new(-5707, 15, -4513) },
    { min = 1125, max = 1174, quest = "IceSideQuest", idx = 2, mob = "Horned Warrior", npc = CFrame.new(-6064.06, 15.24, -4902.97), spawn = CFrame.new(-6341, 15, -5723) },
    { min = 1175, max = 1199, quest = "FireSideQuest", idx = 1, mob = "Magma Ninja", npc = CFrame.new(-5428.03, 15.06, -5299.43), spawn = CFrame.new(-5449, 76, -5808) },
    { min = 1200, max = 1249, quest = "FireSideQuest", idx = 2, mob = "Lava Pirate", npc = CFrame.new(-5428.03, 15.06, -5299.43), spawn = CFrame.new(-5213, 49, -4701) },
    { min = 1250, max = 1274, quest = "ShipQuest1", idx = 1, mob = "Ship Deckhand", npc = CFrame.new(1037.80, 125.09, 32911.60), spawn = CFrame.new(1212, 150, 33059) },
    { min = 1275, max = 1299, quest = "ShipQuest1", idx = 2, mob = "Ship Engineer", npc = CFrame.new(1037.80, 125.09, 32911.60), spawn = CFrame.new(919, 43, 32779) },
    { min = 1300, max = 1324, quest = "ShipQuest2", idx = 1, mob = "Ship Steward", npc = CFrame.new(968.80, 125.09, 33244.12), spawn = CFrame.new(919, 129, 33436) },
    { min = 1325, max = 1349, quest = "ShipQuest2", idx = 2, mob = "Ship Officer", npc = CFrame.new(968.80, 125.09, 33244.12), spawn = CFrame.new(1036, 181, 33315) },
    { min = 1350, max = 1374, quest = "FrostQuest", idx = 1, mob = "Arctic Warrior", npc = CFrame.new(5667.65, 26.79, -6486.08), spawn = CFrame.new(5966, 62, -6179) },
    { min = 1375, max = 1424, quest = "FrostQuest", idx = 2, mob = "Snow Lurker", npc = CFrame.new(5667.65, 26.79, -6486.08), spawn = CFrame.new(5407, 69, -6880) },
    { min = 1425, max = 1449, quest = "ForgottenQuest", idx = 1, mob = "Sea Soldier", npc = CFrame.new(-3054.44, 235.54, -10142.81), spawn = CFrame.new(-3028, 64, -9775) },
    { min = 1450, max = 1499, quest = "ForgottenQuest", idx = 2, mob = "Water Fighter", npc = CFrame.new(-3054.44, 235.54, -10142.81), spawn = CFrame.new(-3352, 285, -10534) },
    { min = 1500, max = 1524, quest = "PiratePortQuest", idx = 1, mob = "Pirate Millionaire", npc = CFrame.new(-290.07, 42.90, 5581.58), spawn = CFrame.new(-245, 47, 5584) },
    { min = 1525, max = 1574, quest = "PiratePortQuest", idx = 2, mob = "Pistol Billionaire", npc = CFrame.new(-290.07, 42.90, 5581.58), spawn = CFrame.new(-187, 86, 6013) },
    { min = 1575, max = 1599, quest = "DragonCrewQuest", idx = 1, mob = "Dragon Crew Warrior", npc = CFrame.new(6735.11, 126.99, -711.09), spawn = CFrame.new(6709, 52, -1139) },
    { min = 1600, max = 1624, quest = "DragonCrewQuest", idx = 2, mob = "Dragon Crew Archer", npc = CFrame.new(6735.11, 126.99, -711.09), spawn = CFrame.new(6668, 481, 329) },
    { min = 1625, max = 1649, quest = "VenomCrewQuest", idx = 1, mob = "Female Islander", npc = CFrame.new(5446.87, 601.62, 749.45), spawn = CFrame.new(4685, 735, 815) },
    { min = 1650, max = 1699, quest = "VenomCrewQuest", idx = 2, mob = "Giant Islander", npc = CFrame.new(5446.87, 601.62, 749.45), spawn = CFrame.new(4729, 590, -36) },
    { min = 1700, max = 1724, quest = "MarineTreeIsland", idx = 1, mob = "Marine Commodore", npc = CFrame.new(2180.54, 27.81, -6741.54), spawn = CFrame.new(2286, 73, -7159) },
    { min = 1725, max = 1774, quest = "MarineTreeIsland", idx = 2, mob = "Marine Rear Admiral", npc = CFrame.new(2180.54, 27.81, -6741.54), spawn = CFrame.new(3656, 160, -7001) },
    { min = 1775, max = 1799, quest = "DeepForestIsland3", idx = 1, mob = "Fishman Raider", npc = CFrame.new(-10581.65, 330.87, -8761.18), spawn = CFrame.new(-10407, 331, -8368) },
    { min = 1800, max = 1824, quest = "DeepForestIsland3", idx = 2, mob = "Fishman Captain", npc = CFrame.new(-10581.65, 330.87, -8761.18), spawn = CFrame.new(-10994, 332, -8940) },
    { min = 1825, max = 1849, quest = "DeepForestIsland", idx = 1, mob = "Forest Pirate", npc = CFrame.new(-13234.04, 331.48, -7625.40), spawn = CFrame.new(-13274, 332, -7769) },
    { min = 1850, max = 1899, quest = "DeepForestIsland", idx = 2, mob = "Mythological Pirate", npc = CFrame.new(-13234.04, 331.48, -7625.40), spawn = CFrame.new(-13680, 501, -6991) },
    { min = 1900, max = 1924, quest = "DeepForestIsland2", idx = 1, mob = "Jungle Pirate", npc = CFrame.new(-12680.38, 389.97, -9902.01), spawn = CFrame.new(-12256, 331, -10485) },
    { min = 1925, max = 1974, quest = "DeepForestIsland2", idx = 2, mob = "Musketeer Pirate", npc = CFrame.new(-12680.38, 389.97, -9902.01), spawn = CFrame.new(-13457, 391, -9859) },
    { min = 1975, max = 1999, quest = "HauntedQuest1", idx = 1, mob = "Reborn Skeleton", npc = CFrame.new(-9479.21, 141.21, 5566.09), spawn = CFrame.new(-8763, 165, 6159) },
    { min = 2000, max = 2024, quest = "HauntedQuest1", idx = 2, mob = "Living Zombie", npc = CFrame.new(-9479.21, 141.21, 5566.09), spawn = CFrame.new(-10144, 138, 5838) },
    { min = 2025, max = 2049, quest = "HauntedQuest2", idx = 1, mob = "Demonic Soul", npc = CFrame.new(-9516.99, 172.01, 6078.46), spawn = CFrame.new(-9505, 172, 6158) },
    { min = 2050, max = 2074, quest = "HauntedQuest2", idx = 2, mob = "Posessed Mummy", npc = CFrame.new(-9516.99, 172.01, 6078.46), spawn = CFrame.new(-9582, 6, 6205) },
    { min = 2075, max = 2099, quest = "NutsIslandQuest", idx = 1, mob = "Peanut Scout", npc = CFrame.new(-2104.39, 38.10, -10194.21), spawn = CFrame.new(-2143, 47, -10029) },
    { min = 2100, max = 2124, quest = "NutsIslandQuest", idx = 2, mob = "Peanut President", npc = CFrame.new(-2104.39, 38.10, -10194.21), spawn = CFrame.new(-1859, 38, -10422) },
    { min = 2125, max = 2149, quest = "IceCreamIslandQuest", idx = 1, mob = "Ice Cream Chef", npc = CFrame.new(-820.64, 65.81, -10965.79), spawn = CFrame.new(-872, 65, -10919) },
    { min = 2150, max = 2199, quest = "IceCreamIslandQuest", idx = 2, mob = "Ice Cream Commander", npc = CFrame.new(-820.64, 65.81, -10965.79), spawn = CFrame.new(-558, 112, -11290) },
    { min = 2200, max = 2224, quest = "CakeQuest1", idx = 1, mob = "Cookie Crafter", npc = CFrame.new(-2021.32, 37.79, -12028.72), spawn = CFrame.new(-2374, 37, -12125) },
    { min = 2225, max = 2249, quest = "CakeQuest1", idx = 2, mob = "Cake Guard", npc = CFrame.new(-2021.32, 37.79, -12028.72), spawn = CFrame.new(-1598, 43, -12244) },
    { min = 2250, max = 2274, quest = "CakeQuest2", idx = 1, mob = "Baking Staff", npc = CFrame.new(-1927.91, 37.79, -12842.53), spawn = CFrame.new(-1887, 77, -12998) },
    { min = 2275, max = 2299, quest = "CakeQuest2", idx = 2, mob = "Head Baker", npc = CFrame.new(-1927.91, 37.79, -12842.53), spawn = CFrame.new(-2216, 82, -12869) },
    { min = 2300, max = 2324, quest = "ChocQuest1", idx = 1, mob = "Cocoa Warrior", npc = CFrame.new(233.22, 29.87, -12201.23), spawn = CFrame.new(-21, 80, -12352) },
    { min = 2325, max = 2349, quest = "ChocQuest1", idx = 2, mob = "Chocolate Bar Battler", npc = CFrame.new(233.22, 29.87, -12201.23), spawn = CFrame.new(582, 77, -12463) },
    { min = 2350, max = 2374, quest = "ChocQuest2", idx = 1, mob = "Sweet Thief", npc = CFrame.new(150.50, 30.69, -12774.50), spawn = CFrame.new(165, 76, -12600) },
    { min = 2375, max = 2399, quest = "ChocQuest2", idx = 2, mob = "Candy Rebel", npc = CFrame.new(150.50, 30.69, -12774.50), spawn = CFrame.new(134, 77, -12876) },
    { min = 2400, max = 2424, quest = "CandyQuest1", idx = 1, mob = "Candy Pirate", npc = CFrame.new(-1150.04, 20.37, -14446.33), spawn = CFrame.new(-1310, 26, -14562) },
    { min = 2425, max = 2449, quest = "CandyQuest1", idx = 2, mob = "Snow Demon", npc = CFrame.new(-1150.04, 20.37, -14446.33), spawn = CFrame.new(-880, 71, -14538) },
    { min = 2450, max = 2474, quest = "TikiQuest1", idx = 1, mob = "Isle Outlaw", npc = CFrame.new(-16547.74, 61.13, -173.41), spawn = CFrame.new(-16442, 116, -264) },
    { min = 2475, max = 2499, quest = "TikiQuest1", idx = 2, mob = "Island Boy", npc = CFrame.new(-16547.74, 61.13, -173.41), spawn = CFrame.new(-16901, 84, -192) },
    { min = 2500, max = 2524, quest = "TikiQuest2", idx = 1, mob = "Sun-kissed Warrior", npc = CFrame.new(-16539.07, 55.68, 1051.57), spawn = CFrame.new(-16349, 86, 1004) },
    { min = 2525, max = 2549, quest = "TikiQuest2", idx = 2, mob = "Isle Champion", npc = CFrame.new(-16539.07, 55.68, 1051.57), spawn = CFrame.new(-16641, 235, 1031) },
    { min = 2550, max = 2574, quest = "TikiQuest3", idx = 1, mob = "Serpent Hunter", npc = CFrame.new(-16665.19, 104.59, 1579.69), spawn = CFrame.new(-16521, 106, 1488) },
    { min = 2575, max = 9999, quest = "TikiQuest3", idx = 2, mob = "Skull Slayer", npc = CFrame.new(-16665.19, 104.59, 1579.69), spawn = CFrame.new(-16855, 122, 1478) }
}

local function GetCurrentQuestData()
    local data = LocalPlayer:FindFirstChild("Data")
    local lvObj = data and data:FindFirstChild("Level")
    local lv = lvObj and lvObj.Value or 1
    if lv >= 1 and lv <= 9 and tostring(LocalPlayer.Team) == "Marines" then
        return { quest = "MarineQuest", idx = 1, mob = "Trainee", npc = CFrame.new(-2709.67, 24.52, 2104.24), spawn = CFrame.new(-2709, 24, 2104) }
    end
    local selected = QuestDatabase[1]
    for _, entry in ipairs(QuestDatabase) do
        if lv >= entry.min and lv <= entry.max then selected = entry break elseif lv > entry.max then selected = entry end
    end
    return selected
end

local function HasItem(itemName)
    for _, box in ipairs({ LocalPlayer.Backpack, LocalPlayer.Character }) do
        if box then
            for _, obj in ipairs(box:GetChildren()) do
                if obj.Name:lower():find(itemName:lower(), 1, true) then return true end
            end
        end
    end
    return false
end

local function StoreAllBackpackFruits()
    for _, box in ipairs({ LocalPlayer.Backpack, LocalPlayer.Character }) do
        if box then
            for _, item in ipairs(box:GetChildren()) do
                if item:IsA("Tool") and (item.Name:find("Fruit") or item:GetAttribute("OriginalName")) then
                    local rawName = item:GetAttribute("OriginalName") or item.Name:gsub(" Fruit", "")
                    SafeInvoke("StoreFruit", rawName .. "-" .. rawName, item)
                end
            end
        end
    end
end

--// ==========================================
--// 建立 Liquid Glass 精簡實戰分頁 (移除所有多餘假功能)
--// ==========================================
local TabMain = UI:CreateTab("農等 / 首領")
local TabRaid = UI:CreateTab("覺醒副本 / 道場")
local TabSea  = UI:CreateTab("駕船出海 / 釣魚")
local TabRace = UI:CreateTab("種族 V2 / V3 / V4")
local TabTele = UI:CreateTab("島嶼傳送 / 商店")
local TabESP  = UI:CreateTab("透視 / 果實 / 加點")
local TabMisc = UI:CreateTab("戰鬥增強 / 診斷")

--// 1. 農等 / 首領
TabMain:Button("⏹ 緊急停止全部自動化 (一鍵全關)", StopAllAutomation)
TabMain:Section("基礎農等與專精")
TabMain:Dropdown("使用武器類型", { "格鬥拳法 (Melee)", "劍術 (Sword)", "惡魔果實 (Blox Fruit)", "槍械 (Gun)" }, "格鬥拳法 (Melee)", function(v)
    local m = { ["格鬥拳法 (Melee)"] = "Melee", ["劍術 (Sword)"] = "Sword", ["惡魔果實 (Blox Fruit)"] = "Blox Fruit", ["槍械 (Gun)"] = "Gun" }
    Config.WeaponTool = m[v] or "Melee"
end)
TabMain:Toggle("自動農等級 (自動接任 + 聚怪連擊)", "AutoFarmLevel", false, function(v) if not v then StopTween() end end)
TabMain:Toggle("自動擊殺最近敵人", "AutoFarmNearest", false, function(v) if not v then StopTween() end end)
TabMain:Toggle("自動刷果實專精 (殘血切果實尾刀)", "AutoFarmMastery", false, function(v) if not v then StopTween() end end)
TabMain:Slider("專精切換血量百分比 (%)", 5, 80, 25, "MasteryHealthPct")
TabMain:Toggle("自動收集地圖寶箱", "AutoCollectChest", false, function(v) if not v then StopTween() end end)

TabMain:Section("首領與材料農取")
local bossOpts = {}
for _, f in ipairs({ ReplicatedStorage, EnemiesFolder }) do
    for _, o in ipairs(f:GetChildren()) do
        local h = o:FindFirstChildOfClass("Humanoid")
        if h and h.DisplayName:find("Boss") and not table.find(bossOpts, o.Name) then table.insert(bossOpts, o.Name) end
    end
end
if #bossOpts == 0 then table.insert(bossOpts, "目前無已載入 Boss") end
TabMain:Dropdown("選擇指定首領 (Boss)", bossOpts, bossOpts[1], function(v) Config.ChooseBoss = v end)
TabMain:Toggle("自動討伐指定首領", "AutoAttackBoss", false, function(v) if not v then StopTween() end end)
TabMain:Toggle("自動討伐所有已生成首領", "AutoAttackAllBoss", false, function(v) if not v then StopTween() end end)

local MaterialTable = {
    ["皮革與廢金屬 (Leather + Scrap)"] = Sea1 and { mobs = { "Pirate", "Brute" }, pos = CFrame.new(-1257, 54, 4091) } or { mobs = { "Pirate Millionaire" }, pos = CFrame.new(-364, 116, 5692) },
    ["天使之翼 (Angel Wings)"] = { mobs = { "Royal Soldier", "Royal Squad" }, pos = CFrame.new(-7742, 5634, -1564) },
    ["岩漿礦石 (Magma Ore)"] = Sea1 and { mobs = { "Military Soldier" }, pos = CFrame.new(-5408, 11, 8456) } or { mobs = { "Lava Pirate" }, pos = CFrame.new(-5241, 50, -4713) },
    ["魚尾 (Fish Tail)"] = Sea1 and { mobs = { "Fishman Warrior" }, pos = CFrame.new(60931, 19, 1574) } or { mobs = { "Fishman Captain", "Fishman Raider" }, pos = CFrame.new(-10679, 398, -8975) },
    ["神秘水滴 (Mystic Droplet)"] = { mobs = { "Water Fighter" }, pos = CFrame.new(-3350, 282, -10527) },
    ["放射性物質 (Radioactive)"] = { mobs = { "Factory Staff" }, pos = CFrame.new(-73, 149, -112) },
    ["吸血鬼尖牙 (Vampire Fang)"] = { mobs = { "Vampire" }, pos = CFrame.new(-6030, 6, -1281) },
    ["火藥 (Gunpowder)"] = { mobs = { "Pistol Billionaire" }, pos = CFrame.new(-394, 135, 5981) },
    ["迷你象牙 (Mini Tusk)"] = { mobs = { "Mythological Pirate" }, pos = CFrame.new(-13510, 584, -6986) },
    ["魔法可可 (Conjured Cocoa)"] = { mobs = { "Cocoa Warrior", "Chocolate Bar Battler" }, pos = CFrame.new(400, 81, -12257) },
    ["龍鱗 (Dragon Scale)"] = { mobs = { "Dragon Crew Archer" }, pos = CFrame.new(6689, 378, 331) }
}
local matKeys = {}
for k in pairs(MaterialTable) do table.insert(matKeys, k) end
TabMain:Dropdown("選擇農取材料", matKeys, matKeys[1], function(v) Config.ChooseMaterial = v end)
TabMain:Toggle("自動農取選定材料", "AutoFarmMaterial", false, function(v) if not v then StopTween() end end)

--// 2. 覺醒副本 / 道場 / 事件
TabRaid:Section("覺醒副本 (Raids)")
local ChipMap = {
    ["火焰晶片 (Flame)"] = "Flame", ["冰凍晶片 (Ice)"] = "Ice", ["震震晶片 (Quake)"] = "Quake",
    ["閃光晶片 (Light)"] = "Light", ["黑暗晶片 (Dark)"] = "Dark", ["蜘蛛晶片 (Spider)"] = "Spider",
    ["響雷晶片 (Rumble)"] = "Rumble", ["岩漿晶片 (Magma)"] = "Magma", ["大佛晶片 (Buddha)"] = "Buddha",
    ["砂礫晶片 (Sand)"] = "Sand", ["不死鳥晶片 (Phoenix)"] = "Phoenix", ["糯米/麵團晶片 (Dough)"] = "Dough"
}
local chipKeys = {}
for k in pairs(ChipMap) do table.insert(chipKeys, k) end
TabRaid:Dropdown("選擇覺醒晶片", chipKeys, "火焰晶片 (Flame)", function(v) Config.SelectChip = ChipMap[v] or "Flame" end)
TabRaid:Button("立即購買選定晶片", function()
    SyncInvoke("RaidsNpc", "Select", Config.SelectChip)
    local _, r = SyncInvoke("RaidsNpc", "Buy", Config.SelectChip)
    UI:Notify(SCRIPT_NAME, "買晶片回應：" .. tostring(r or "已發送請求"), 3)
end)
TabRaid:Toggle("全自動覺醒副本 (買晶片 + 進艙啟動 + 清怪)", "AutoRaid", false, function(v) if not v then StopTween() end end)

TabRaid:Section("世界事件與特殊任務")
TabRaid:Toggle("自動農骨頭 (第三海鬧鬼城堡)", "AutoFarmBones", false, function(v) if not v then StopTween() end end)
TabRaid:Button("骨頭隨機抽獎 (死亡之王)", function() SafeInvoke("Bones", "Buy", 1, 1) end)
TabRaid:Toggle("自動蛋糕王子 / 麵團王 (刷 500 怪 + 討伐)", "AutoCakePrince", false, function(v) if not v then StopTween() end end)
TabRaid:Toggle("自動精英獵人 (Elite Hunter)", "AutoEliteHunter", false, function(v) if not v then StopTween() end end)
TabRaid:Toggle("自動海賊襲擊 (海上城堡防守)", "AutoPiratesSea", false, function(v) if not v then StopTween() end end)
TabRaid:Toggle("自動打 SMILE 工廠核心 (第二海)", "AutoFactory", false, function(v) if not v then StopTween() end end)
TabRaid:Toggle("自動龍族道場 & 龍緞帶任務 (第三海)", "AutoDragonDojo", false, function(v) if not v then StopTween() end end)
TabRaid:Toggle("自動彩色武裝色任務 (第三海)", "AutoRainbowHaki", false, function(v) if not v then StopTween() end end)

--// 3. 駕船出海 / 釣魚
TabSea:Section("雙軌推進自動駕船出海")
local BoatMap = {
    ["守護者號 (Guardian)"] = "Guardian",
    ["海賊大帆船 (PirateGrandBrigade)"] = "PirateGrandBrigade",
    ["哨兵號 (Sentinel)"] = "Sentinel",
    ["海賊雙桅船 (PirateBrigade)"] = "PirateBrigade",
    ["執法者號 (Enforcer)"] = "Enforcer",
    ["奇蹟號 (Miracle)"] = "Miracle"
}
TabSea:Dropdown("選擇自動購買船隻", { "守護者號 (Guardian)", "海賊大帆船 (PirateGrandBrigade)", "哨兵號 (Sentinel)", "海賊雙桅船 (PirateBrigade)", "執法者號 (Enforcer)", "奇蹟號 (Miracle)" }, "守護者號 (Guardian)", function(v)
    Config.SelectBoat = BoatMap[v] or "Guardian"
end)
TabSea:Slider("船隻巡航加速倍率", 80, 380, 240, "BoatSpeed")
TabSea:Toggle("全自動買船並駕船向外海巡航", "AutoSailSea", false, function(v)
    if not v then StopBoatNavigation() StopTween() end
end)
TabSea:Toggle("自動擊殺海上事件 (海王類/恐怖鯊/海賊船)", "AutoFarmSea", false, function(v)
    if not v then StopTween() end
end)
TabSea:Toggle("自動飛往海市蜃樓島 / 史前火山島", "AutoMirageIsland", false, function(v) if not v then StopTween() end end)
TabSea:Toggle("自動收集狐狸島藍焰", "AutoCollectAzureEmber", false, function(v) if not v then StopTween() end end)

TabSea:Section("自動釣魚系統")
TabSea:Toggle("釣魚時魚餌不足自動購買", "AutoBuyBait", true)
TabSea:Toggle("全自動釣魚 (自動拋竿 + 偵測浮標下沉收竿)", "AutoFishing", false)

--// 4. 種族 V2 / V3 / V4
TabRace:Section("種族進化任務")
TabRace:Toggle("全自動種族 V2 進化 (第二海採花)", "AutoRaceV2", false, function(v) if not v then StopTween() end end)
TabRace:Toggle("全自動種族 V3 進化 (第二海接任回報)", "AutoRaceV3", false, function(v) if not v then StopTween() end end)
TabRace:Button("傳送至第三海時間神殿", function()
    if Sea3 then SafeInvoke("requestEntrance", Vector3.new(28282.57, 14896.85, 105.10)) end
end)
TabRace:Toggle("能量滿自動開啟 V4 覺醒變身 (自動按 Y)", "AutoRaceV4Awaken", false)
TabRace:Toggle("自動開啟種族 V3 技能 (自動按 T)", "AutoRaceSkillT", false)

--// 5. 島嶼傳送 / 商店
TabTele:Section("跨海與島嶼傳送")
TabTele:Button("傳送至第一海", function() SafeInvoke("TravelMain") end)
TabTele:Button("傳送至第二海", function() SafeInvoke("TravelDressrosa") end)
TabTele:Button("傳送至第三海", function() SafeInvoke("TravelZou") end)

local IslandCN = {
    ["Windmill Village"] = "風車村", ["Jungle"] = "叢林島", ["Pirate Village"] = "海賊村",
    ["Desert"] = "沙漠島", ["Frozen Village"] = "冰封村", ["Marine Fortress"] = "海軍要塞",
    ["Skylands"] = "空島下層", ["Prison"] = "推進城監獄", ["Colosseum"] = "鬥技場",
    ["Magma Village"] = "岩漿村", ["Underwater City"] = "魚人島 (第一海)", ["Fountain City"] = "噴泉城",
    ["Kingdom of Rose"] = "薔薇王國", ["Cafe"] = "咖啡廳 (第二海安全區)", ["Mansion"] = "豪宅",
    ["Green Zone"] = "綠色地帶", ["Graveyard"] = "墓地島", ["Snow Mountain"] = "雪山",
    ["Hot and Cold"] = "冰火島", ["Cursed Ship"] = "詛咒幽靈船", ["Ice Castle"] = "冰之城堡",
    ["Forgotten Island"] = "被遺忘的島嶼", ["Port Town"] = "港口小鎮", ["Hydra Island"] = "九頭蛇島",
    ["Great Tree"] = "巨樹島", ["Floating Turtle"] = "浮龜島", ["Castle on the Sea"] = "海上城堡",
    ["Haunted Castle"] = "鬧鬼城堡", ["Cake Loaf"] = "蛋糕島", ["Tiki Outpost"] = "提基前哨站"
}
local islandLabels, labelToRaw = {}, {}
local locsFolder = WorldOrigin:FindFirstChild("Locations")
if locsFolder then
    for _, loc in ipairs(locsFolder:GetChildren()) do
        if not labelToRaw[IslandCN[loc.Name] or loc.Name] then
            local lbl = IslandCN[loc.Name] or loc.Name
            labelToRaw[lbl] = loc.Name
            table.insert(islandLabels, lbl)
        end
    end
end
if #islandLabels == 0 then table.insert(islandLabels, "無可用島嶼") end
TabTele:Dropdown("選擇目標島嶼", islandLabels, islandLabels[1], function(v) Config.SelectedIsland = labelToRaw[v] or v end)
TabTele:Button("前往選定島嶼", function()
    local lf = WorldOrigin:FindFirstChild("Locations")
    local target = lf and lf:FindFirstChild(Config.SelectedIsland)
    if target then TweenTo(target.CFrame * CFrame.new(0, 150, 0)) end
end)

TabTele:Section("常用技能與拳法商店")
local QuickShop = {
    { "購買月步 (Geppo)", { "BuyHaki", "Geppo" } },
    { "購買武裝色霸氣 (Buso)", { "BuyHaki", "Buso" } },
    { "購買剃 (Soru)", { "BuyHaki", "Soru" } },
    { "購買見聞色霸氣 (Ken)", { "KenTalk", "Buy" } },
    { "購買神人拳 (Godhuman)", { "BuyGodhuman" } },
    { "購買血腥藝術 (Sanguine Art)", { "BuySanguineArt" } },
    { "購買龍爪拳 (Dragon Talon)", { "BuyDragonTalon" } },
    { "購買電爪 (Electric Claw)", { "BuyElectricClaw" } },
    { "購買鯊人空手道 (Sharkman)", { "BuySharkmanKarate" } },
    { "重置屬性點數 (Reset Stats)", { "BlackbeardReward", "Refund", "2" } },
    { "隨機重抽種族 (Race Reroll)", { "BlackbeardReward", "Reroll", "2" } }
}
for _, item in ipairs(QuickShop) do
    TabTele:Button(item[1], function() SafeInvoke(table.unpack(item[2])) end)
end

--// 6. 透視 / 果實 / 加點
TabESP:Section("高相容隔牆透視 (BillboardGui 雙引擎)")
TabESP:Toggle("惡魔果實位置與距離透視", "ESPFruit", false)
TabESP:Toggle("寶箱位置與距離透視", "ESPChest", false)
TabESP:Toggle("玩家位置與距離透視", "ESPPlayer", false)
TabESP:Toggle("海島與特殊島嶼透視 (含海市蜃樓/狐狸島)", "ESPIsland", false)

TabESP:Section("惡魔果實自動化")
TabESP:Button("立即隨機抽取惡魔果實", function()
    SyncInvoke("Cousin", "Check")
    local _, res = SyncInvoke("Cousin", "Buy")
    UI:Notify(SCRIPT_NAME, "抽果實回應：" .. tostring(res or "已發送請求"), 4)
end)
TabESP:Toggle("自動定時抽果實 (每 5 秒嘗試)", "AutoRandomFruit", false)
TabESP:Toggle("自動尋找並飛行拾取地圖果實", "AutoFindFruit", false, function(v) if not v then StopTween() end end)
TabESP:Button("立即將背包果實存入倉庫", StoreAllBackpackFruits)
TabESP:Toggle("自動將背包果實存入倉庫", "AutoStoreFruit", false)

TabESP:Section("自動屬性加點")
TabESP:Dropdown("選擇加點屬性", { "近戰 (Melee)", "防禦 (Defense)", "刀劍 (Sword)", "槍砲 (Gun)", "惡魔果實 (Demon Fruit)" }, "近戰 (Melee)", function(v)
    local sm = { ["近戰 (Melee)"] = "Melee", ["防禦 (Defense)"] = "Defense", ["刀劍 (Sword)"] = "Sword", ["槍砲 (Gun)"] = "Gun", ["惡魔果實 (Demon Fruit)"] = "Demon Fruit" }
    Config.SelectedStat = sm[v] or "Melee"
end)
TabESP:Toggle("自動分配屬性點數", "AutoStats", false)

--// 7. 戰鬥增強 / 診斷
TabMisc:Section("連擊與生存輔助")
TabMisc:Toggle("全自動普攻連擊", "AutoPunch", true)
TabMisc:Toggle("極速攻速連擊", "FastAttack", true)
TabMisc:Toggle("自動施放 Z / X / C 招式", "AutoSkill", true)
TabMisc:Toggle("自動開啟武裝色霸氣", "AutoHaki", true)
TabMisc:Toggle("自動開啟見聞色霸氣", "AutoKen", false)
TabMisc:Toggle("自動聚怪", "BringMob", true)
TabMisc:Toggle("殘血保命升空回血 (Auto Safe Mode)", "AutoSafeMode", false)
TabMisc:Slider("保命觸發血量百分比 (%)", 10, 60, 28, "SafeHealthPct")
TabMisc:Toggle("水上行走 (Water Walk)", "WaterWalk", false)
TabMisc:Toggle("空中無限跳 (Infinite Jump)", "InfiniteJump", false)
TabMisc:Slider("飛行移動速度", 80, 450, 300, "TweenSpeed")

TabMisc:Section("環境探測與最佳化")
TabMisc:Button("📡 匯出自動收集的 NPC / Remote 診斷報告", ExportAutoCollectedDiagnostics)
TabMisc:Button("移除霧氣與雨天特效", function()
    Lighting.FogEnd = 100000
    local rain = Lighting:FindFirstChild("RainCorrection")
    if rain then rain.Enabled = false end
end)

--// ==========================================
--// 主自動化迴圈
--// ==========================================
local patrolIdx, lastQuestAcceptTick, lastPrepTick = 1, 0, 0

task.spawn(function()
    while State.Running do
        local ok, err = pcall(function()
            if Config.AutoSailSea or Config.AutoFarmSea then RunAutoSailAndSeaFarm() return end

            if Config.AutoRaid then
                if Sea1 then SetToggle("AutoRaid", false) return end
                local hrp = GetHRP()
                if not hrp then return end
                local lf = WorldOrigin:FindFirstChild("Locations")
                if lf then
                    for i = 1, 5 do
                        local isl = lf:FindFirstChild("Island " .. i)
                        if isl and (isl.Position - hrp.Position).Magnitude < 4500 then
                            SetStatus("覺醒副本：清怪推進中")
                            local near, minD = nil, math.huge
                            for _, e in ipairs(EnemiesFolder:GetChildren()) do
                                if IsAlive(e) then
                                    local p = GetModelPart(e)
                                    if p and (p.Position - hrp.Position).Magnitude < minD then
                                        minD = (p.Position - hrp.Position).Magnitude
                                        near = e
                                    end
                                end
                            end
                            if near then PerformCombatAttack(near) return end
                            if (isl.Position - hrp.Position).Magnitude > 140 then TweenTo(isl.CFrame * CFrame.new(0, 75, 0)) return end
                        end
                    end
                end
                local sciCFrame = Sea2 and CFrame.new(-6438.73, 250.64, -4501.50) or CFrame.new(-5017.40, 314.84, -2823.01)
                if not HasItem("Microchip") and not HasItem("Chip") then
                    SetStatus("覺醒副本：飛向科學家購買晶片")
                    if GetDistance(sciCFrame) > 35 then TweenTo(sciCFrame) return end
                    if tick() - lastPrepTick >= 1.8 then
                        lastPrepTick = tick()
                        SafeInvoke("RaidsNpc", "Select", Config.SelectChip)
                        SafeInvoke("RaidsNpc", "Buy", Config.SelectChip)
                    end
                    return
                end
                SetStatus("覺醒副本：進入傳送艙啟動")
                if GetDistance(sciCFrame) > 10 then
                    TweenTo(sciCFrame)
                else
                    StopTween()
                    SetAntiGravity(true)
                    if tick() - lastPrepTick >= 1.2 then
                        lastPrepTick = tick()
                        SafeInvoke("RaidsNpc", "Start")
                        InteractNearby(180)
                    end
                end
                return
            end

            if Config.AutoDragonDojo then
                if not Sea3 then SetToggle("AutoDragonDojo", false) return end
                for _, obj in ipairs(Workspace:GetDescendants()) do
                    if obj:IsA("BasePart") and (obj.Name == "BlazeEmber" or obj.Name == "DragonRibbon") and GetDistance(obj.CFrame) <= 2500 then
                        TweenTo(obj.CFrame)
                        if GetDistance(obj.CFrame) <= 22 then TouchPart(obj) end
                        return
                    end
                end
                local dojoPos = CFrame.new(5863.45, 1208.35, 872.60)
                if not GetActiveQuestText() and GetDistance(dojoPos) > 16 then
                    TweenTo(dojoPos)
                    return
                elseif not GetActiveQuestText() then
                    StopTween()
                    if tick() - lastPrepTick >= 1.5 then
                        lastPrepTick = tick()
                        InteractNearby(45)
                        SafeInvoke("DragonDojo", "RequestQuest")
                        SafeInvoke("DojoTrainer", "RequestQuest")
                    end
                end
                local mob = FindEnemyByNames({ "Dragon Crew Warrior", "Dragon Crew Archer", "Hydra Enforcer", "Venomous Assailant" })
                if mob then PerformCombatAttack(mob) else TweenTo(CFrame.new(6709, 52, -1139)) end
                return
            end

            if Config.AutoRainbowHaki then
                if not Sea3 then SetToggle("AutoRainbowHaki", false) return end
                local act = GetActiveQuestText()
                if not act then
                    local hp = CFrame.new(-11892.07, 930.57, -8760.15)
                    if GetDistance(hp) > 16 then TweenTo(hp) return end
                    StopTween()
                    if tick() - lastPrepTick >= 1.5 then
                        lastPrepTick = tick()
                        InteractNearby(45)
                        SafeInvoke("HornedMan", "Bet")
                    end
                    return
                end
                local boss = FindEnemyByNames({ "Stone", "Island Empress", "Kilo Admiral", "Captain Elephant", "Beautiful Pirate" })
                if boss then PerformCombatAttack(boss) end
                return
            end

            if Config.AutoRaceV2 and Sea2 then
                local f1, f2, f3 = HasItem("Flower 1"), HasItem("Flower 2"), HasItem("Flower 3")
                local alc = CFrame.new(-2779.83, 72.96, -3574.02)
                if f1 and f2 and f3 then
                    if GetDistance(alc) > 16 then TweenTo(alc) else SafeInvoke("Alchemist", "3") end
                    return
                end
                if not f1 or not f2 then
                    for _, obj in ipairs(Workspace:GetChildren()) do
                        if (obj.Name == "Flower1" and not f1) or (obj.Name == "Flower2" and not f2) then
                            local p = GetModelPart(obj)
                            if p and p.Transparency < 1 then
                                TweenTo(p.CFrame)
                                if GetDistance(p.CFrame) <= 20 then TouchPart(p) end
                                return
                            end
                        end
                    end
                end
                if not f3 then
                    local sm = FindEnemyByNames({ "Swan Pirate" })
                    if sm then PerformCombatAttack(sm) else TweenTo(CFrame.new(1068, 137, 1322)) end
                    return
                end
                if GetDistance(alc) > 16 then TweenTo(alc) else SafeInvoke("Alchemist", "2") end
                return
            end

            if Config.AutoRaceV3 and Sea2 then
                local aro = CFrame.new(-1981.14, 123.38, -76.54)
                if GetDistance(aro) > 16 then TweenTo(aro) else SafeInvoke("Wenlocktoad", "2") SafeInvoke("Wenlocktoad", "3") end
                return
            end

            if Config.AutoFactory and Sea2 then
                local core = FindEnemyByNames({ "Core" })
                if core then PerformCombatAttack(core) else TweenTo(CFrame.new(448.46, 199.35, -441.38)) end
                return
            end

            if Config.AutoFarmLevel then
                local q = GetCurrentQuestData()
                SetStatus("自動農等：" .. q.mob)
                if State.LastQuestNpcName ~= q.quest then
                    State.LastQuestNpcName = q.quest
                    State.QuestTryCount = 0
                end
                local activeText = GetActiveQuestText()
                local valid = activeText and string.find(activeText, q.mob, 1, true) ~= nil
                if valid then
                    State.QuestTryCount = 0
                elseif State.QuestTryCount < 3 then
                    if activeText and not valid then SafeInvoke("AbandonQuest") end
                    if GetDistance(q.npc) > 14 then
                        TweenTo(q.npc * CFrame.new(0, 3, 0))
                    else
                        SetAntiGravity(true)
                        if tick() - lastQuestAcceptTick >= 1.2 then
                            lastQuestAcceptTick = tick()
                            State.QuestTryCount += 1
                            SafeInvoke("StartQuest", q.quest, q.idx)
                        end
                    end
                    return
                end

                local target = FindEnemyByNames({ q.mob })
                if target then
                    if Config.AutoFarmMastery then
                        local hum = target:FindFirstChildOfClass("Humanoid")
                        if hum and hum.MaxHealth > 0 and (hum.Health / hum.MaxHealth * 100) <= Config.MasteryHealthPct then
                            PerformCombatAttack(target, "Blox Fruit")
                            return
                        end
                    end
                    PerformCombatAttack(target)
                else
                    local spawns = GetSpawnPoints(q.mob, q.spawn)
                    if #spawns > 0 then
                        if patrolIdx > #spawns then patrolIdx = 1 end
                        local nextPt = spawns[patrolIdx] * CFrame.new(0, 12, 0)
                        TweenTo(nextPt)
                        if GetDistance(nextPt) < 30 then
                            patrolIdx += 1
                            if patrolIdx > #spawns then State.QuestTryCount = 0 end
                        end
                    end
                end
                return
            end

            if Config.AutoFarmNearest then
                local hrp = GetHRP()
                if hrp then
                    local near, minD = nil, math.huge
                    for _, e in ipairs(EnemiesFolder:GetChildren()) do
                        if IsAlive(e) then
                            local p = GetModelPart(e)
                            if p and (p.Position - hrp.Position).Magnitude < minD then
                                minD = (p.Position - hrp.Position).Magnitude
                                near = e
                            end
                        end
                    end
                    if near then PerformCombatAttack(near) end
                end
                return
            end

            if Config.AutoAttackBoss and Config.ChooseBoss ~= "" and Config.ChooseBoss ~= "目前無已載入 Boss" then
                local boss = FindEnemyByNames({ Config.ChooseBoss })
                if boss then PerformCombatAttack(boss) end
                return
            end

            if Config.AutoAttackAllBoss then
                for _, e in ipairs(EnemiesFolder:GetChildren()) do
                    if IsAlive(e) and e:GetAttribute("IsBoss") then PerformCombatAttack(e) return end
                end
                return
            end

            if Config.AutoFarmMaterial and Config.ChooseMaterial ~= "" then
                local mat = MaterialTable[Config.ChooseMaterial]
                if mat then
                    local mob = FindEnemyByNames(mat.mobs)
                    if mob then PerformCombatAttack(mob) elseif mat.pos then TweenTo(mat.pos) end
                end
                return
            end

            if Config.AutoFarmBones then
                local mob = FindEnemyByNames({ "Reborn Skeleton", "Living Zombie", "Demonic Soul", "Posessed Mummy" })
                if mob then PerformCombatAttack(mob) else TweenTo(CFrame.new(-9506, 172, 6032)) end
                return
            end

            if Config.AutoCakePrince then
                local boss = FindEnemyByNames({ "Cake Prince", "Dough King" })
                if boss then PerformCombatAttack(boss) return end
                local mob = FindEnemyByNames({ "Cookie Crafter", "Cake Guard", "Baking Staff", "Head Baker" })
                if mob then PerformCombatAttack(mob) else TweenTo(CFrame.new(-2091, 70, -12142)) end
                return
            end

            if Config.AutoEliteHunter then
                local elite = FindEnemyByNames({ "Diablo", "Deandre", "Urban" })
                if elite then PerformCombatAttack(elite) elseif not GetActiveQuestText() then SafeInvoke("EliteHunter") end
                return
            end

            if Config.AutoPiratesSea then
                local pirate = FindEnemyByNames({
                    "Galley Pirate", "Galley Captain", "Raider", "Mercenary", "Vampire", "Zombie",
                    "Snow Trooper", "Winter Warrior", "Lab Subordinate", "Horned Warrior", "Magma Ninja",
                    "Lava Pirate", "Ship Deckhand", "Ship Engineer", "Ship Steward", "Ship Officer",
                    "Arctic Warrior", "Snow Lurker", "Sea Soldier", "Water Fighter"
                }, 1800)
                if pirate then PerformCombatAttack(pirate) else TweenTo(CFrame.new(-5543, 313, -2964)) end
                return
            end

            if Config.AutoMirageIsland then
                local lf = WorldOrigin:FindFirstChild("Locations")
                local m = lf and (lf:FindFirstChild("Mirage Island") or lf:FindFirstChild("Prehistoric Island"))
                if m then TweenTo(m.CFrame * CFrame.new(0, 140, 0)) end
                return
            end

            if Config.AutoCollectAzureEmber then
                for _, obj in ipairs(Workspace:GetDescendants()) do
                    if obj:IsA("BasePart") and (obj.Name == "AzureEmber" or obj.Name == "AttachedAzureEmber") then
                        TweenTo(obj.CFrame)
                        if GetDistance(obj.CFrame) <= 22 then TouchPart(obj) end
                        return
                    end
                end
                return
            end

            if Config.AutoFindFruit then
                for _, obj in ipairs(Workspace:GetChildren()) do
                    if (obj:IsA("Tool") or obj:IsA("Model")) and (obj.Name:find("Fruit") or obj:GetAttribute("OriginalName")) then
                        local p = GetModelPart(obj)
                        if p then
                            TweenTo(p.CFrame)
                            if GetDistance(p.CFrame) <= 22 then TouchPart(p) end
                            return
                        end
                    end
                end
            end

            if Config.AutoCollectChest then
                local hrp = GetHRP()
                if hrp then
                    local best, minD = nil, math.huge
                    for _, chest in ipairs(CollectionService:GetTagged("_ChestTagged")) do
                        if chest and chest:IsA("BasePart") and not chest:GetAttribute("IsDisabled") and chest.Transparency < 1 then
                            local d = (chest.Position - hrp.Position).Magnitude
                            if d < minD then minD = d best = chest end
                        end
                    end
                    if best then
                        TweenTo(best.CFrame)
                        if GetDistance(best.CFrame) <= 22 then TouchPart(best) end
                        return
                    end
                end
            end

            SetStatus("待機中")
        end)
        task.wait(ok and 0.06 or 0.25)
    end
end)

--// ==========================================
--// 高相容 ESP 透視與輔助迴圈 (每 0.4 秒刷新)
--// ==========================================
local lastFishCastTick, lastBaitBuyTick, lastBobberY, lastKenTick, lastRaceTTick, lastV4YTick = 0, 0, nil, 0, 0, 0

task.spawn(function()
    while State.Running do
        pcall(function()
            local validKeys = {}

            -- 1. 惡魔果實透視
            if Config.ESPFruit then
                for _, obj in ipairs(Workspace:GetDescendants()) do
                    if (obj:IsA("Tool") or obj:IsA("Model")) and (obj.Name:find("Fruit") or obj:GetAttribute("OriginalName")) then
                        if not Players:GetPlayerFromCharacter(obj.Parent) and obj.Parent ~= LocalPlayer.Backpack then
                            local part = GetModelPart(obj)
                            if part then
                                local k = "Fruit_" .. tostring(obj:GetDebugId())
                                validKeys[k] = true
                                UpsertBillboardESP(k, part, "🍎 " .. tostring(obj:GetAttribute("OriginalName") or obj.Name), Color3.fromRGB(255, 95, 95))
                            end
                        end
                    end
                end
            end

            -- 2. 寶箱透視
            if Config.ESPChest then
                for _, chest in ipairs(CollectionService:GetTagged("_ChestTagged")) do
                    if chest and chest:IsA("BasePart") and not chest:GetAttribute("IsDisabled") and chest.Transparency < 1 then
                        local k = "Chest_" .. tostring(chest:GetDebugId())
                        validKeys[k] = true
                        UpsertBillboardESP(k, chest, "💰 寶箱", Color3.fromRGB(255, 215, 70))
                    end
                end
            end

            -- 3. 玩家透視
            if Config.ESPPlayer then
                for _, plr in ipairs(Players:GetPlayers()) do
                    if plr ~= LocalPlayer and plr.Character then
                        local pHrp = plr.Character:FindFirstChild("HumanoidRootPart")
                        if pHrp then
                            local k = "Plr_" .. tostring(plr.UserId)
                            validKeys[k] = true
                            UpsertBillboardESP(k, pHrp, "👤 " .. plr.DisplayName, Color3.fromRGB(95, 205, 255))
                        end
                    end
                end
            end

            -- 4. 海島與特殊島嶼透視
            if Config.ESPIsland then
                local lf = WorldOrigin:FindFirstChild("Locations")
                if lf then
                    for _, loc in ipairs(lf:GetChildren()) do
                        if loc:IsA("BasePart") then
                            local k = "Isl_" .. loc.Name
                            validKeys[k] = true
                            local cn = IslandCN[loc.Name] or loc.Name
                            UpsertBillboardESP(k, loc, "🏝 " .. cn, Color3.fromRGB(130, 255, 175))
                        end
                    end
                end
            end

            PruneStaleESP(validKeys)

            -- 屬性加點 / 存果 / 釣魚 / 見聞色 / 種族技能
            if Config.AutoStats then
                local data = LocalPlayer:FindFirstChild("Data")
                local pts = data and data:FindFirstChild("Points")
                if pts and pts.Value > 0 then SafeInvoke("AddPoint", Config.SelectedStat, math.min(pts.Value, 3)) end
            end
            if Config.AutoStoreFruit then StoreAllBackpackFruits() end
            if Config.AutoKen and CommE and LocalPlayer.Character and not LocalPlayer.Character:FindFirstChild("Highlight") and (tick() - lastKenTick >= 2.5) then
                lastKenTick = tick()
                pcall(function() CommE:FireServer("Ken", true) end)
            end
            if Config.AutoRaceSkillT and (tick() - lastRaceTTick >= 3.0) then
                lastRaceTTick = tick()
                PressKey(Enum.KeyCode.T, 0x54)
            end
            if Config.AutoRaceV4Awaken and LocalPlayer.Character then
                local re = LocalPlayer.Character:FindFirstChild("RaceEnergy")
                local rt = LocalPlayer.Character:FindFirstChild("RaceTransformed")
                if re and re.Value >= 1 and (not rt or not rt.Value) and (tick() - lastV4YTick >= 1.5) then
                    lastV4YTick = tick()
                    PressKey(Enum.KeyCode.Y, 0x59)
                end
            end
            if Config.AutoFishing then
                if Config.AutoBuyBait and (tick() - lastBaitBuyTick >= 15.0) then
                    lastBaitBuyTick = tick()
                    SafeInvoke("Fishing", "BuyBait", Config.SelectBait, 5)
                end
                local char = LocalPlayer.Character
                local hum = char and char:FindFirstChildOfClass("Humanoid")
                local tool = char and char:FindFirstChildWhichIsA("Tool")
                if (not tool or not tool.Name:lower():find("rod")) and hum then
                    for _, t in ipairs(LocalPlayer.Backpack:GetChildren()) do
                        if t:IsA("Tool") and t.Name:lower():find("rod") then hum:EquipTool(t) tool = t break end
                    end
                end
                if tool and tool.Name:lower():find("rod") then
                    local bobber = tool:FindFirstChild("Bobber", true) or Workspace:FindFirstChild(LocalPlayer.Name .. "_Bobber")
                    if not bobber then
                        lastBobberY = nil
                        if tick() - lastFishCastTick >= 2.0 then lastFishCastTick = tick() tool:Activate() end
                    else
                        local bPart = GetModelPart(bobber)
                        if bPart then
                            local curY = bPart.Position.Y
                            if (lastBobberY and (lastBobberY - curY) > 0.65) or (tick() - lastFishCastTick >= 12.0) then
                                lastFishCastTick = tick() lastBobberY = nil tool:Activate()
                            else
                                lastBobberY = curY
                            end
                        end
                    end
                end
            end
        end)
        task.wait(0.35)
    end
end)

--// 水上行走與無限跳躍
table.insert(State.Connections, UserInputService.JumpRequest:Connect(function()
    if Config.InfiniteJump and LocalPlayer.Character then
        local hum = LocalPlayer.Character:FindFirstChildOfClass("Humanoid")
        if hum then hum:ChangeState(Enum.HumanoidStateType.Jumping) end
    end
end))

table.insert(State.Connections, RunService.Stepped:Connect(function()
    if Config.WaterWalk then
        local water = Workspace:FindFirstChild("Map") and Workspace.Map:FindFirstChild("WaterBase-Plane")
        if water and water:IsA("BasePart") then water.CanCollide = true end
    end
end))

--// 定時抽果與防掛機
task.spawn(function()
    while State.Running do
        if Config.AutoRandomFruit then
            pcall(function() SyncInvoke("Cousin", "Check") SyncInvoke("Cousin", "Buy") end)
        end
        task.wait(5.0)
    end
end)

table.insert(State.Connections, LocalPlayer.Idled:Connect(function()
    pcall(function() VirtualUser:CaptureController() VirtualUser:ClickButton2(Vector2.new()) end)
end))

--// 清理函數
_G.KANLINNIA_CLEANUP = function()
    State.Running = false
    StopBoatNavigation()
    StopTween()
    for _, conn in ipairs(State.Connections) do pcall(function() conn:Disconnect() end) end
    if UI and UI.ScreenGui then pcall(function() UI.ScreenGui:Destroy() end) end
end

UI:Notify(SCRIPT_NAME, "V3.00 Liquid Glass 液態玻璃重構版載入完成！左上角膠囊已徹底移除。", 5)
