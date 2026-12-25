--// ==========================================
--// 純本地深紫色儀表板 UI (相容 Rayfield Gen2 API)
--// ==========================================
local LocalUI = {}
local StatsService = game:GetService("Stats")
local StartClock = os.clock()

function LocalUI:CreateWindow(opts)
    local guiParent = CoreGui
    pcall(function()
        if type(gethui) == "function" then guiParent = gethui() end
    end)

    local Theme = {
        Bg = Color3.fromRGB(15, 11, 24),
        Panel = Color3.fromRGB(22, 16, 36),
        Card = Color3.fromRGB(30, 22, 48),
        CardHover = Color3.fromRGB(40, 30, 64),
        Accent = Color3.fromRGB(130, 75, 245),
        Text = Color3.fromRGB(238, 230, 255),
        Muted = Color3.fromRGB(150, 130, 190),
        Bad = Color3.fromRGB(255, 95, 115),
    }

    local function Make(cls, props, parent)
        local inst = Instance.new(cls)
        for k, v in pairs(props or {}) do inst[k] = v end
        if parent then inst.Parent = parent end
        return inst
    end

    local SG = Make("ScreenGui", {
        Name = "KANLINNIA_Dashboard_V5",
        ResetOnSpawn = false,
        IgnoreGuiInset = true,
        ZIndexBehavior = Enum.ZIndexBehavior.Sibling,
    }, guiParent)

    -- 縮小膠囊按鈕
    local Pill = Make("TextButton", {
        Position = UDim2.new(0, 14, 0.5, -18),
        Size = UDim2.fromOffset(190, 36),
        BackgroundColor3 = Theme.Panel,
        Text = "KANLINNIA hubX (展開)",
        Font = Enum.Font.GothamBold,
        TextColor3 = Theme.Text,
        TextSize = 12,
        Visible = false,
    }, SG)
    Make("UICorner", { CornerRadius = UDim.new(1, 0) }, Pill)
    Make("UIStroke", { Color = Theme.Accent, Thickness = 1.4 }, Pill)

    -- 主視窗
    local Main = Make("Frame", {
        AnchorPoint = Vector2.new(0.5, 0.5),
        Position = UDim2.fromScale(0.5, 0.5),
        Size = UDim2.fromOffset(820, 500),
        BackgroundColor3 = Theme.Bg,
        BorderSizePixel = 0,
        ClipsDescendants = true,
    }, SG)
    Make("UICorner", { CornerRadius = UDim.new(0, 14) }, Main)
    Make("UIStroke", { Color = Theme.Accent, Thickness = 1.5, Transparency = 0.4 }, Main)

    -- 頂部標題列 (支援拖曳)
    local TopBar = Make("Frame", {
        Size = UDim2.new(1, 0, 0, 50),
        BackgroundColor3 = Theme.Panel,
        BorderSizePixel = 0,
    }, Main)

    do
        local dragging, dragStart, startPos
        TopBar.InputBegan:Connect(function(inp)
            if inp.UserInputType == Enum.UserInputType.MouseButton1 or inp.UserInputType == Enum.UserInputType.Touch then
                dragging, dragStart, startPos = true, inp.Position, Main.Position
            end
        end)
        UserInputService.InputChanged:Connect(function(inp)
            if dragging and (inp.UserInputType == Enum.UserInputType.MouseMovement or inp.UserInputType == Enum.UserInputType.Touch) then
                local d = inp.Position - dragStart
                Main.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + d.X, startPos.Y.Scale, startPos.Y.Offset + d.Y)
            end
        end)
        UserInputService.InputEnded:Connect(function(inp)
            if inp.UserInputType == Enum.UserInputType.MouseButton1 or inp.UserInputType == Enum.UserInputType.Touch then
                dragging = false
            end
        end)
    end

    Make("TextLabel", {
        Position = UDim2.fromOffset(18, 7),
        Size = UDim2.fromOffset(260, 20),
        BackgroundTransparency = 1,
        Font = Enum.Font.FredokaOne,
        Text = (opts and opts.name) or "KANLINNIA hubX 喜蝦",
        TextColor3 = Theme.Text,
        TextSize = 16,
        TextXAlignment = Enum.TextXAlignment.Left,
    }, TopBar)

    Make("TextLabel", {
        Position = UDim2.fromOffset(18, 27),
        Size = UDim2.fromOffset(260, 16),
        BackgroundTransparency = 1,
        Font = Enum.Font.Gotham,
        Text = (opts and opts.subtitle) or (SCRIPT_VERSION .. " • " .. SeaTag),
        TextColor3 = Theme.Muted,
        TextSize = 11,
        TextXAlignment = Enum.TextXAlignment.Left,
    }, TopBar)

    local MinBtn = Make("TextButton", {
        AnchorPoint = Vector2.new(1, 0.5),
        Position = UDim2.new(1, -50, 0.5, 0),
        Size = UDim2.fromOffset(28, 28),
        BackgroundColor3 = Theme.Card,
        Text = "—",
        Font = Enum.Font.GothamBold,
        TextColor3 = Theme.Text,
        TextSize = 13,
    }, TopBar)
    Make("UICorner", { CornerRadius = UDim.new(0, 6) }, MinBtn)
    MinBtn.MouseButton1Click:Connect(function()
        Main.Visible = false
        Pill.Visible = true
    end)
    Pill.MouseButton1Click:Connect(function()
        Main.Visible = true
        Pill.Visible = false
    end)

    local CloseBtn = Make("TextButton", {
        AnchorPoint = Vector2.new(1, 0.5),
        Position = UDim2.new(1, -14, 0.5, 0),
        Size = UDim2.fromOffset(28, 28),
        BackgroundColor3 = Theme.Card,
        Text = "X",
        Font = Enum.Font.GothamBold,
        TextColor3 = Theme.Bad,
        TextSize = 13,
    }, TopBar)
    Make("UICorner", { CornerRadius = UDim.new(0, 6) }, CloseBtn)
    CloseBtn.MouseButton1Click:Connect(function()
        if _G.KANLINNIA_CLEANUP then _G.KANLINNIA_CLEANUP() else SG:Destroy() end
    end)

    -- 左側 Sidebar (Player Info + 分頁選單)
    local Side = Make("Frame", {
        Position = UDim2.fromOffset(12, 62),
        Size = UDim2.fromOffset(186, 424),
        BackgroundColor3 = Theme.Panel,
        BorderSizePixel = 0,
    }, Main)
    Make("UICorner", { CornerRadius = UDim.new(0, 10) }, Side)

    local Avatar = Make("ImageLabel", {
        AnchorPoint = Vector2.new(0.5, 0),
        Position = UDim2.new(0.5, 0, 0, 12),
        Size = UDim2.fromOffset(48, 48),
        BackgroundColor3 = Theme.Card,
        BorderSizePixel = 0,
    }, Side)
    Make("UICorner", { CornerRadius = UDim.new(1, 0) }, Avatar)
    task.spawn(function()
        local ok, img = pcall(function()
            return Players:GetUserThumbnailAsync(LocalPlayer.UserId, Enum.ThumbnailType.HeadShot, Enum.ThumbnailSize.Size100x100)
        end)
        if ok and img then Avatar.Image = img end
    end)

    Make("TextLabel", {
        Position = UDim2.fromOffset(8, 64),
        Size = UDim2.new(1, -16, 0, 16),
        BackgroundTransparency = 1,
        Font = Enum.Font.GothamBold,
        Text = LocalPlayer.DisplayName,
        TextColor3 = Theme.Text,
        TextSize = 12,
        TextTruncate = Enum.TextTruncate.AtEnd,
    }, Side)

    local StatLbl = Make("TextLabel", {
        Position = UDim2.fromOffset(8, 82),
        Size = UDim2.new(1, -16, 0, 16),
        BackgroundTransparency = 1,
        Font = Enum.Font.Gotham,
        Text = "FPS: -- | PING: --",
        TextColor3 = Theme.Muted,
        TextSize = 10,
    }, Side)

    local TabList = Make("ScrollingFrame", {
        Position = UDim2.fromOffset(8, 108),
        Size = UDim2.new(1, -16, 1, -118),
        BackgroundTransparency = 1,
        ScrollBarThickness = 2,
        CanvasSize = UDim2.new(),
        AutomaticCanvasSize = Enum.AutomaticSize.Y,
    }, Side)
    Make("UIListLayout", { Padding = UDim.new(0, 6) }, TabList)

    -- 底部狀態列 (顯示當前 StatusText)
    local StatusBar = Make("Frame", {
        Position = UDim2.fromOffset(210, 444),
        Size = UDim2.fromOffset(598, 42),
        BackgroundColor3 = Theme.Panel,
        BorderSizePixel = 0,
    }, Main)
    Make("UICorner", { CornerRadius = UDim.new(0, 10) }, StatusBar)

    local StatusTextLbl = Make("TextLabel", {
        Position = UDim2.fromOffset(14, 0),
        Size = UDim2.new(1, -28, 1, 0),
        BackgroundTransparency = 1,
        Font = Enum.Font.GothamSemibold,
        Text = "狀態：待機中",
        TextColor3 = Theme.Text,
        TextSize = 12,
        TextXAlignment = Enum.TextXAlignment.Left,
        TextTruncate = Enum.TextTruncate.AtEnd,
    }, StatusBar)

    -- 定期更新 FPS / Ping / 狀態
    task.spawn(function()
        local frames, lastT = 0, os.clock()
        local conn = RunService.RenderStepped:Connect(function() frames += 1 end)
        table.insert(State.Connections, conn)
        while State.Running and SG.Parent do
            task.wait(1)
            local now = os.clock()
            local fps = math.floor(frames / math.max(0.01, now - lastT))
            frames, lastT = 0, now
            local ping = 0
            pcall(function() ping = math.floor(StatsService.Network.ServerStatsItem["Data Ping"]:GetValue()) end)
            local sec = math.floor(now - StartClock)
            StatLbl.Text = string.format("FPS %d | %dms | %dm%ds", fps, ping, math.floor(sec / 60), sec % 60)
            StatusTextLbl.Text = "狀態：" .. tostring(State.StatusText or "待機中")
        end
    end)

    -- 通知系統
    local NotifHolder = Make("Frame", {
        AnchorPoint = Vector2.new(1, 1),
        Position = UDim2.new(1, -18, 1, -18),
        Size = UDim2.fromOffset(270, 260),
        BackgroundTransparency = 1,
    }, SG)
    Make("UIListLayout", {
        VerticalAlignment = Enum.VerticalAlignment.Bottom,
        Padding = UDim.new(0, 6),
    }, NotifHolder)

    function LocalUI:Notify(nOpts)
        local card = Make("Frame", {
            Size = UDim2.new(1, 0, 0, 56),
            BackgroundColor3 = Theme.Panel,
            BorderSizePixel = 0,
        }, NotifHolder)
        Make("UICorner", { CornerRadius = UDim.new(0, 8) }, card)
        Make("UIStroke", { Color = Theme.Accent, Thickness = 1.2 }, card)
        Make("TextLabel", {
            Position = UDim2.fromOffset(10, 6),
            Size = UDim2.new(1, -20, 0, 16),
            BackgroundTransparency = 1,
            Font = Enum.Font.GothamBold,
            Text = tostring(nOpts.title or "通知"),
            TextColor3 = Theme.Text,
            TextSize = 12,
            TextXAlignment = Enum.TextXAlignment.Left,
        }, card)
        Make("TextLabel", {
            Position = UDim2.fromOffset(10, 24),
            Size = UDim2.new(1, -20, 0, 26),
            BackgroundTransparency = 1,
            Font = Enum.Font.Gotham,
            Text = tostring(nOpts.content or ""),
            TextColor3 = Theme.Muted,
            TextSize = 11,
            TextWrapped = true,
            TextXAlignment = Enum.TextXAlignment.Left,
        }, card)
        task.delay(nOpts.duration or 3.5, function()
            if card and card.Parent then card:Destroy() end
        end)
    end

    function LocalUI:Destroy()
        if SG and SG.Parent then SG:Destroy() end
    end

    local winObj = {}
    local allTabs = {}

    function winObj:CreateTab(tOpts)
        local tName = (tOpts and tOpts.name) or "分頁"
        local page = Make("ScrollingFrame", {
            Position = UDim2.fromOffset(210, 62),
            Size = UDim2.fromOffset(598, 370),
            BackgroundColor3 = Theme.Panel,
            BorderSizePixel = 0,
            ScrollBarThickness = 3,
            CanvasSize = UDim2.new(),
            AutomaticCanvasSize = Enum.AutomaticSize.Y,
            Visible = (#allTabs == 0),
        }, Main)
        Make("UICorner", { CornerRadius = UDim.new(0, 10) }, page)
        Make("UIPadding", {
            PaddingTop = UDim.new(0, 10),
            PaddingLeft = UDim.new(0, 10),
            PaddingRight = UDim.new(0, 10),
            PaddingBottom = UDim.new(0, 10),
        }, page)
        Make("UIListLayout", { Padding = UDim.new(0, 7) }, page)

        local btn = Make("TextButton", {
            Size = UDim2.new(1, 0, 0, 32),
            BackgroundColor3 = (#allTabs == 0) and Theme.Accent or Theme.Card,
            Text = tName,
            Font = Enum.Font.GothamSemibold,
            TextColor3 = (#allTabs == 0) and Color3.new(1, 1, 1) or Theme.Muted,
            TextSize = 11,
            TextTruncate = Enum.TextTruncate.AtEnd,
        }, TabList)
        Make("UICorner", { CornerRadius = UDim.new(0, 7) }, btn)

        local rec = { Page = page, Button = btn }
        table.insert(allTabs, rec)

        btn.MouseButton1Click:Connect(function()
            for _, t in ipairs(allTabs) do
                t.Page.Visible = false
                t.Button.BackgroundColor3 = Theme.Card
                t.Button.TextColor3 = Theme.Muted
            end
            page.Visible = true
            btn.BackgroundColor3 = Theme.Accent
            btn.TextColor3 = Color3.new(1, 1, 1)
        end)

        local tab = {}

        function tab:CreateDivider()
            Make("Frame", {
                Size = UDim2.new(1, 0, 0, 1),
                BackgroundColor3 = Theme.CardHover,
                BorderSizePixel = 0,
            }, page)
        end

        function tab:CreateButton(bOpts)
            local b = Make("TextButton", {
                Size = UDim2.new(1, 0, 0, 34),
                BackgroundColor3 = Theme.Card,
                Text = tostring(bOpts.name or "Button"),
                Font = Enum.Font.GothamSemibold,
                TextColor3 = Theme.Text,
                TextSize = 12,
            }, page)
            Make("UICorner", { CornerRadius = UDim.new(0, 8) }, b)
            b.MouseButton1Click:Connect(function()
                if bOpts.callback then task.spawn(bOpts.callback) end
            end)
            return b
        end

        function tab:CreateToggle(gOpts)
            local state = gOpts.default or false
            local row = Make("Frame", {
                Size = UDim2.new(1, 0, 0, 36),
                BackgroundColor3 = Theme.Card,
                BorderSizePixel = 0,
            }, page)
            Make("UICorner", { CornerRadius = UDim.new(0, 8) }, row)
            Make("TextLabel", {
                Position = UDim2.fromOffset(12, 0),
                Size = UDim2.new(1, -74, 1, 0),
                BackgroundTransparency = 1,
                Font = Enum.Font.GothamSemibold,
                Text = tostring(gOpts.name or "Toggle"),
                TextColor3 = Theme.Text,
                TextSize = 11.5,
                TextXAlignment = Enum.TextXAlignment.Left,
                TextTruncate = Enum.TextTruncate.AtEnd,
            }, row)
            local sw = Make("TextButton", {
                AnchorPoint = Vector2.new(1, 0.5),
                Position = UDim2.new(1, -12, 0.5, 0),
                Size = UDim2.fromOffset(42, 22),
                BackgroundColor3 = state and Theme.Accent or Color3.fromRGB(55, 45, 75),
                Text = "",
            }, row)
            Make("UICorner", { CornerRadius = UDim.new(1, 0) }, sw)
            local knob = Make("Frame", {
                AnchorPoint = Vector2.new(0, 0.5),
                Position = state and UDim2.new(1, -19, 0.5, 0) or UDim2.new(0, 3, 0.5, 0),
                Size = UDim2.fromOffset(16, 16),
                BackgroundColor3 = Color3.new(1, 1, 1),
            }, sw)
            Make("UICorner", { CornerRadius = UDim.new(1, 0) }, knob)

            local function apply(val, fireCb)
                state = (val == true)
                TweenService:Create(sw, TweenInfo.new(0.14), {
                    BackgroundColor3 = state and Theme.Accent or Color3.fromRGB(55, 45, 75)
                }):Play()
                TweenService:Create(knob, TweenInfo.new(0.14), {
                    Position = state and UDim2.new(1, -19, 0.5, 0) or UDim2.new(0, 3, 0.5, 0)
                }):Play()
                if fireCb and gOpts.callback then task.spawn(gOpts.callback, state) end
            end

            sw.MouseButton1Click:Connect(function() apply(not state, true) end)
            return {
                Set = function(_, v) apply(v, false) end
            }
        end

        function tab:CreateSlider(sOpts)
            local minV, maxV = sOpts.min or 0, sOpts.max or 100
            local val = math.clamp(sOpts.default or minV, minV, maxV)
            local row = Make("Frame", {
                Size = UDim2.new(1, 0, 0, 46),
                BackgroundColor3 = Theme.Card,
                BorderSizePixel = 0,
            }, page)
            Make("UICorner", { CornerRadius = UDim.new(0, 8) }, row)
            local lbl = Make("TextLabel", {
                Position = UDim2.fromOffset(12, 4),
                Size = UDim2.new(1, -24, 0, 18),
                BackgroundTransparency = 1,
                Font = Enum.Font.GothamSemibold,
                Text = string.format("%s: %d", tostring(sOpts.name or "Slider"), val),
                TextColor3 = Theme.Text,
                TextSize = 11.5,
                TextXAlignment = Enum.TextXAlignment.Left,
            }, row)
            local bar = Make("TextButton", {
                Position = UDim2.fromOffset(12, 28),
                Size = UDim2.new(1, -24, 0, 8),
                BackgroundColor3 = Theme.Bg,
                Text = "",
                AutoButtonColor = false,
            }, row)
            Make("UICorner", { CornerRadius = UDim.new(1, 0) }, bar)
            local fill = Make("Frame", {
                Size = UDim2.new((val - minV) / math.max(1, maxV - minV), 0, 1, 0),
                BackgroundColor3 = Theme.Accent,
                BorderSizePixel = 0,
            }, bar)
            Make("UICorner", { CornerRadius = UDim.new(1, 0) }, fill)

            local sliding = false
            local function update(x)
                local pct = math.clamp((x - bar.AbsolutePosition.X) / math.max(1, bar.AbsoluteSize.X), 0, 1)
                val = math.floor(minV + (maxV - minV) * pct + 0.5)
                fill.Size = UDim2.new(pct, 0, 1, 0)
                lbl.Text = string.format("%s: %d", tostring(sOpts.name or "Slider"), val)
                if sOpts.callback then sOpts.callback(val) end
            end
            bar.InputBegan:Connect(function(inp)
                if inp.UserInputType == Enum.UserInputType.MouseButton1 or inp.UserInputType == Enum.UserInputType.Touch then
                    sliding = true
                    update(inp.Position.X)
                end
            end)
            UserInputService.InputChanged:Connect(function(inp)
                if sliding and (inp.UserInputType == Enum.UserInputType.MouseMovement or inp.UserInputType == Enum.UserInputType.Touch) then
                    update(inp.Position.X)
                end
            end)
            UserInputService.InputEnded:Connect(function(inp)
                if inp.UserInputType == Enum.UserInputType.MouseButton1 or inp.UserInputType == Enum.UserInputType.Touch then
                    sliding = false
                end
            end)
        end

        function tab:CreateDropdown(dOpts)
            local list = dOpts.options or {}
            local idx = 1
            for i, v in ipairs(list) do
                if v == dOpts.default then idx = i break end
            end
            local btn = Make("TextButton", {
                Size = UDim2.new(1, 0, 0, 36),
                BackgroundColor3 = Theme.Card,
                Text = string.format("%s：%s  ▼", tostring(dOpts.name or "選項"), tostring(list[idx] or "")),
                Font = Enum.Font.GothamSemibold,
                TextColor3 = Theme.Text,
                TextSize = 11.5,
                TextTruncate = Enum.TextTruncate.AtEnd,
            }, page)
            Make("UICorner", { CornerRadius = UDim.new(0, 8) }, btn)
            btn.MouseButton1Click:Connect(function()
                if #list == 0 then return end
                idx = (idx % #list) + 1
                btn.Text = string.format("%s：%s  ▼", tostring(dOpts.name or "選項"), tostring(list[idx]))
                if dOpts.callback then dOpts.callback(list[idx]) end
            end)
        end

        function tab:CreateColorPicker(cOpts)
            local palette = {
                cOpts.default or Color3.fromRGB(255, 95, 95),
                Color3.fromRGB(255, 215, 70),
                Color3.fromRGB(95, 205, 255),
                Color3.fromRGB(130, 255, 175),
                Color3.fromRGB(185, 110, 255),
                Color3.fromRGB(255, 255, 255),
            }
            local idx = 1
            local row = Make("Frame", {
                Size = UDim2.new(1, 0, 0, 34),
                BackgroundColor3 = Theme.Card,
                BorderSizePixel = 0,
            }, page)
            Make("UICorner", { CornerRadius = UDim.new(0, 8) }, row)
            Make("TextLabel", {
                Position = UDim2.fromOffset(12, 0),
                Size = UDim2.new(1, -64, 1, 0),
                BackgroundTransparency = 1,
                Font = Enum.Font.GothamSemibold,
                Text = tostring(cOpts.name or "顏色"),
                TextColor3 = Theme.Text,
                TextSize = 11.5,
                TextXAlignment = Enum.TextXAlignment.Left,
            }, row)
            local swatch = Make("TextButton", {
                AnchorPoint = Vector2.new(1, 0.5),
                Position = UDim2.new(1, -12, 0.5, 0),
                Size = UDim2.fromOffset(36, 20),
                BackgroundColor3 = palette[idx],
                Text = "",
            }, row)
            Make("UICorner", { CornerRadius = UDim.new(0, 5) }, swatch)
            swatch.MouseButton1Click:Connect(function()
                idx = (idx % #palette) + 1
                swatch.BackgroundColor3 = palette[idx]
                if cOpts.callback then cOpts.callback(palette[idx]) end
            end)
        end

        return tab
    end

    return winObj
end

local Rayfield = LocalUI
local Window = Rayfield:CreateWindow({
    name = "KANLINNIA hubX 喜蝦",
    subtitle = SCRIPT_VERSION .. " • " .. SeaTag .. " 本地儀表板版"
})
