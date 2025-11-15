--// Universal Game Tyrant v5.1 (FIXED)
--// "Scan everything. Show *real* data. No placeholders."

if not getgenv().TYRANT then
    getgenv().TYRANT = {
        Active = false,
        Data = {Remotes={}, Scripts={}, ModuleTables={}, Tools={}, AntiCheat={}, Others={}, FullInstances={}},
        GUI = {},
        ItemCount = 0,
        LastPath = "",
        TyrantMode = true
    }
end

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local StarterGui = game:GetService("StarterGui")
local HttpService = game:GetService("HttpService")
local PlayerScripts = Players.LocalPlayer:WaitForChild("PlayerScripts")

local TYRANT_REMOTE = Instance.new("BindableEvent")
TYRANT_REMOTE.Name = "TyrantScanComplete"
TYRANT_REMOTE.Parent = (gethui and gethui()) or Players.LocalPlayer:WaitForChild("PlayerGui")

--// === HONEST DECOMPILER (no fake bytecode) ===
local function TYRANT_DECOMPILE(module)
    local result = "--// TYRANT ModuleScript Inspector v2\n"
    result = result .. "--// Path: " .. module:GetFullName() .. "\n\n"
    
    if not module:IsA("ModuleScript") then
        return result .. "-- ERROR: Not a ModuleScript\nreturn nil"
    end
    
    local success, loaded = pcall(function() return require(module) end)
    if not success then
        return result .. "-- ERROR: require() failed: " .. tostring(loaded) .. "\nreturn nil"
    end
    
    if type(loaded) ~= "table" then
        return result .. "--// Module returns type: " .. type(loaded) .. "\nreturn " .. tostring(loaded)
    end
    
    local visited = {}
    local functionCount, tableCount = 0, 0
    
    local function serialize(tbl, indent)
        indent = indent or ""
        if visited[tbl] then return "--[[ CYCLIC REFERENCE ]]" end
        visited[tbl] = true
        
        local lines = {"{"}
        for k, v in pairs(tbl) do
            local keyStr = type(k) == "string" and '["' .. tostring(k) .. '"]' or "[" .. tostring(k) .. "]"
            local valueStr = ""
            
            if type(v) == "table" then
                tableCount = tableCount + 1
                valueStr = serialize(v, indent .. "    ")
            elseif type(v) == "string" then
                valueStr = '"' .. v:gsub('"', '\\"') .. '"'
            elseif type(v) == "function" then
                functionCount = functionCount + 1
                --// Try to get real function info (if debug.info exists)
                local info = pcall(function() return debug.info(v, "sln") end)
                if info then
                    valueStr = "--[[ Function: " .. tostring(v) .. " | Params: " .. debug.info(v, "n") .. " ]]"
                else
                    valueStr = "--[[ Native Function: " .. tostring(v) .. " ]]"
                end
            else
                valueStr = tostring(v)
            end
            
            table.insert(lines, indent .. "    " .. keyStr .. " = " .. valueStr .. ",")
        end
        table.insert(lines, indent .. "}")
        return table.concat(lines, "\n")
    end
    
    local serialized = serialize(loaded)
    result = result .. "--// Stats: " .. functionCount .. " functions, " .. tableCount .. " sub-tables\n"
    result = result .. "return " .. serialized
    return result
end

--// === GUI (FIXED CANVAS UPDATES) ===
local function BUILD_TYRANT_GUI()
    local ScreenGui = Instance.new("ScreenGui")
    ScreenGui.Name = "TyrantV5"
    ScreenGui.ResetOnSpawn = false
    ScreenGui.Parent = (gethui and gethui()) or Players.LocalPlayer:WaitForChild("PlayerGui")

    local Main = Instance.new("Frame")
    Main.Size = UDim2.new(0, 600, 0, 450)
    Main.Position = UDim2.new(0.5, -300, 0.5, -225)
    Main.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
    Main.BackgroundTransparency = 0.1
    Main.BorderSizePixel = 0
    Main.Active = true
    Main.Draggable = true
    Main.Parent = ScreenGui

    Instance.new("UICorner", Main).CornerRadius = UDim.new(0, 8)
    
    local Stroke = Instance.new("UIStroke")
    Stroke.Color = Color3.fromRGB(255, 0, 0)
    Stroke.Thickness = 2
    Stroke.Parent = Main
    spawn(function()
        while Stroke do
            for i = 0, 1, 0.02 do if Stroke then Stroke.Transparency = i; wait(0.02) end end
            for i = 1, 0, -0.02 do if Stroke then Stroke.Transparency = i; wait(0.02) end end
        end
    end)

    local Title = Instance.new("TextLabel")
    Title.Size = UDim2.new(1, 0, 0, 20)
    Title.BackgroundTransparency = 1
    Title.Text = "🔥 TYRANT DUMP ENGINE v5.1"
    Title.Font = Enum.Font.GothamBold
    Title.TextSize = 14
    Title.TextColor3 = Color3.fromRGB(255, 0, 0)
    Title.Parent = Main

    local TabButtons = Instance.new("Frame")
    TabButtons.Size = UDim2.new(1, 0, 0, 25)
    TabButtons.Position = UDim2.new(0, 0, 0, 20)
    TabButtons.BackgroundTransparency = 1
    TabButtons.Parent = Main

    local Tabs = {"ALL", "SCRIPTS", "REMOTES", "MODULES", "ANTICHEAT"}
    local TabFrames = {}
    for i, tabName in ipairs(Tabs) do
        local btn = Instance.new("TextButton")
        btn.Size = UDim2.new(0, 115, 1, 0)
        btn.Position = UDim2.new(0, (i-1)*115 + 5, 0, 0)
        btn.BackgroundColor3 = i == 1 and Color3.fromRGB(50, 50, 50) or Color3.fromRGB(20, 20, 20)
        btn.Text = tabName
        btn.Font = Enum.Font.GothamBold
        btn.TextSize = 9
        btn.TextColor3 = Color3.fromRGB(255, 255, 255)
        btn.Parent = TabButtons
        
        local frame = Instance.new("ScrollingFrame")
        frame.Size = UDim2.new(1, -10, 1, -120)
        frame.Position = UDim2.new(0, 5, 0, 70)
        frame.BackgroundTransparency = 0.5
        frame.BorderSizePixel = 0
        frame.ScrollBarThickness = 4
        frame.ScrollBarImageColor3 = Color3.fromRGB(0, 255, 0)
        frame.CanvasSize = UDim2.new(0, 0, 0, 0) --// IMPORTANT: Reset canvas
        frame.Visible = i == 1
        frame.Parent = Main
        
        local listLayout = Instance.new("UIListLayout")
        listLayout.SortOrder = Enum.SortOrder.LayoutOrder
        listLayout.Parent = frame
        
        --// Auto-update canvas size
        listLayout:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(function()
            frame.CanvasSize = UDim2.new(0, 0, 0, listLayout.AbsoluteContentSize.Y)
        end)
        
        TabFrames[tabName] = frame
    end

    local Status = Instance.new("TextLabel")
    Status.Name = "Status"
    Status.Size = UDim2.new(1, -20, 0, 14)
    Status.Position = UDim2.new(0, 10, 1, -105)
    Status.BackgroundTransparency = 1
    Status.Text = "Tyrant Mode: ON | Idle..."
    Status.Font = Enum.Font.Code
    Status.TextSize = 9
    Status.TextColor3 = Color3.fromRGB(255, 100, 100)
    Status.TextXAlignment = Enum.TextXAlignment.Left
    Status.Parent = Main

    local ScanBTN = Instance.new("TextButton") --// CHANGED: "HARVEST" -> "SCAN"
    ScanBTN.Size = UDim2.new(0, 90, 0, 30)
    ScanBTN.Position = UDim2.new(0, 10, 1, -35)
    ScanBTN.BackgroundColor3 = Color3.fromRGB(0, 255, 0)
    ScanBTN.Text = "SCAN" --// CHANGED
    ScanBTN.Font = Enum.Font.GothamBold
    ScanBTN.TextSize = 11
    ScanBTN.TextColor3 = Color3.fromRGB(0, 0, 0)
    ScanBTN.Parent = Main

    local CopyBTN = Instance.new("TextButton") --// CHANGED: "DECOMPILE ALL" -> "COPY"
    CopyBTN.Size = UDim2.new(0, 90, 0, 30)
    CopyBTN.Position = UDim2.new(0, 105, 1, -35)
    CopyBTN.BackgroundColor3 = Color3.fromRGB(255, 0, 255)
    CopyBTN.Text = "COPY ALL" --// CHANGED
    CopyBTN.Font = Enum.Font.GothamBold
    CopyBTN.TextSize = 10
    CopyBTN.TextColor3 = Color3.fromRGB(255, 255, 255)
    CopyBTN.Parent = Main

    local ClearBTN = Instance.new("TextButton") --// CHANGED: "NUKE" -> "DELETE"
    ClearBTN.Size = UDim2.new(0, 90, 0, 30)
    ClearBTN.Position = UDim2.new(0, 200, 1, -35)
    ClearBTN.BackgroundColor3 = Color3.fromRGB(255, 0, 0)
    ClearBTN.Text = "DELETE" --// CHANGED
    ClearBTN.Font = Enum.Font.GothamBold
    ClearBTN.TextSize = 11
    ClearBTN.TextColor3 = Color3.fromRGB(255, 255, 255)
    ClearBTN.Parent = Main

    getgenv().TYRANT.GUI = {
        Main = Main,
        Status = Status,
        ScanBTN = ScanBTN,
        CopyBTN = CopyBTN,
        ClearBTN = ClearBTN,
        TabFrames = TabFrames
    }

    ScanBTN.MouseButton1Click:Connect(function()
        getgenv().TYRANT.Active = not getgenv().TYRANT.Active
        ScanBTN.BackgroundColor3 = getgenv().TYRANT.Active and Color3.fromRGB(255, 50, 50) or Color3.fromRGB(0, 255, 0)
        ScanBTN.Text = getgenv().TYRANT.Active and "STOP" or "SCAN"
    end)
end
BUILD_TYRANT_GUI()

--// === CREATE ITEM (NOW WITH DEBUG LOGGING) ===
local function TYRANT_CREATE_ITEM(name, path, category, preview, data, color, tab)
    local frame = getgenv().TYRANT.GUI.TabFrames[tab or "ALL"]
    if not frame then warn("TAB NOT FOUND:", tab); return end
    
    local Item = Instance.new("TextLabel")
    Item.Size = UDim2.new(1, -10, 0, 16)
    Item.BackgroundTransparency = 1
    Item.Text = string.format(" %s [%s] %s", name, category, preview or "")
    Item.Font = Enum.Font.Code
    Item.TextSize = 8
    Item.TextColor3 = color or Color3.fromRGB(200,200,200)
    Item.TextXAlignment = Enum.TextXAlignment.Left
    Item.Parent = frame
    
    warn("CREATED ITEM:", name, "in", tab, "Preview:", preview) --// DEBUG
    
    local isPressed = false
    Item.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 then
            isPressed = true
            spawn(function()
                wait(0.5)
                if isPressed and data then
                    pcall(function()
                        toclipboard(data)
                        Item.TextColor3 = Color3.fromRGB(0,255,0)
                        Item.Text = " ✅ COPIED: " .. name
                        wait(0.8)
                        Item.Text = string.format(" %s [%s] %s", name, category, preview or "")
                        Item.TextColor3 = color
                    end)
                end
            end)
        end
    end)
    Item.InputEnded:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 then
            isPressed = false
        end
    end)
end

--// === ANTI-CHEAT HEURISTICS ===
local function DETECT_ANTICHEAT(inst, source)
    if not source or source == "" then return false end
    local redFlags = {
        "getfenv", "setfenv", "loadstring", "hookfunction", "hookmetamethod",
        "firesignal", "fireproximityprompt", "getrawmetatable", "checkcaller",
        "identifyexecutor", "Drawing.new", "syn", "krnl", "fluxus", "script-ware"
    }
    local suspicious = false
    for _, flag in ipairs(redFlags) do
        if source:lower():find(flag:lower()) then
            suspicious = true
            break
        end
    end
    if suspicious then
        table.insert(getgenv().TYRANT.Data.AntiCheat, {
            Name = inst.Name,
            Path = inst:GetFullName(),
            Reason = "Blacklisted API detected"
        })
        TYRANT_CREATE_ITEM(inst.Name, inst:GetFullName(), "ANTICHEAT", "FLAGGED", source, Color3.fromRGB(255,0,0), "ANTICHEAT")
    end
    return suspicious
end

--// === TYRANT SCAN (RECURSIVE) ===
local function TYRANT_SCAN(parent, depth)
    if not getgenv().TYRANT.Active then return end
    for _, child in pairs(parent:GetChildren()) do
        if not getgenv().TYRANT.Active then break end
        if getgenv().TYRANT.ItemCount > 50000 then break end
        
        getgenv().TYRANT.ItemCount = getgenv().TYRANT.ItemCount + 1
        getgenv().TYRANT.LastPath = child:GetFullName()
        
        pcall(function()
            --// SCRIPTS
            if child:IsA("LocalScript") or child:IsA("Script") then
                local success, source = pcall(function() return child.Source end)
                if success and source and source ~= "" then
                    DETECT_ANTICHEAT(child, source)
                    table.insert(getgenv().TYRANT.Data.Scripts, {
                        Name = child.Name,
                        Path = child:GetFullName(),
                        Type = child.ClassName,
                        Source = source
                    })
                    TYRANT_CREATE_ITEM(child.Name, child:GetFullName(), child.ClassName, string.format("%d chars", #source), source, Color3.fromRGB(255,200,0), "SCRIPTS")
                end
                
            --// MODULESCRIPTS (with honest decomp)
            elseif child:IsA("ModuleScript") then
                local success, source = pcall(function() return child.Source end)
                if success and source then DETECT_ANTICHEAT(child, source) end
                
                local decompiled = TYRANT_DECOMPILE(child)
                table.insert(getgenv().TYRANT.Data.ModuleTables, {
                    Name = child.Name,
                    Path = child:GetFullName(),
                    Decompiled = decompiled
                })
                TYRANT_CREATE_ITEM(child.Name, child:GetFullName(), "ModuleScript", "Decompiled", decompiled, Color3.fromRGB(255,100,255), "MODULES")
                
            --// REMOTES (all types)
            elseif child:IsA("RemoteEvent") or child:IsA("RemoteFunction") or child:IsA("UnreliableRemoteEvent") or child:IsA("UnreliableRemoteFunction") then
                table.insert(getgenv().TYRANT.Data.Remotes, {
                    Name = child.Name,
                    Path = child:GetFullName(),
                    Type = child.ClassName
                })
                TYRANT_CREATE_ITEM(child.Name, child:GetFullName(), child.ClassName, "", child:GetFullName(), Color3.fromRGB(0,200,255), "REMOTES")
                
            --// TOOLS
            elseif child:IsA("Tool") then
                table.insert(getgenv().TYRANT.Data.Tools, {
                    Name = child.Name,
                    Path = child:GetFullName(),
                    Grip = tostring(child.Grip)
                })
                TYRANT_CREATE_ITEM(child.Name, child:GetFullName(), "Tool", "Grip: " .. tostring(child.Grip), child:GetFullName(), Color3.fromRGB(100,255,100), "OTHERS")
                
            --// EVERYTHING ELSE
            elseif getgenv().TYRANT.TyrantMode then
                table.insert(getgenv().TYRANT.Data.Others, {
                    Name = child.Name,
                    Path = child:GetFullName(),
                    Type = child.ClassName
                })
                TYRANT_CREATE_ITEM(child.Name, child:GetFullName(), child.ClassName, "Instance", child:GetFullName(), Color3.fromRGB(150,150,150), "OTHERS")
            end
            
            getgenv().TYRANT.GUI.Progress.Text = string.format("Items: %d | Current: %s", getgenv().TYRANT.ItemCount, child.Name)
            
            if #child:GetChildren() > 0 then
                wait(0.005)
                TYRANT_SCAN(child, depth + 1)
            end
        end)
    end
end

--// === MAIN SCANNER (WITH VERBOSE STATUS) ===
spawn(function()
    while true do
        if getgenv().TYRANT.Active then
            --// RESET
            getgenv().TYRANT.Data = {Remotes={}, Scripts={}, ModuleTables={}, Tools={}, AntiCheat={}, Others={}, FullInstances={}}
            getgenv().TYRANT.ItemCount = 0
            for _, frame in pairs(getgenv().TYRANT.GUI.TabFrames) do
                for _, child in pairs(frame:GetChildren()) do
                    if child:IsA("GuiObject") and child.Name ~= "UIListLayout" then child:Destroy() end
                end
            end
            
            local services = {
                {Service = ReplicatedStorage, Name = "ReplicatedStorage"},
                {Service = Workspace, Name = "Workspace"},
                {Service = Players, Name = "Players"},
                {Service = PlayerScripts, Name = "PlayerScripts"},
                {Service = game:GetService("Lighting"), Name = "Lighting"},
                {Service = game:GetService("StarterGui"), Name = "StarterGui"},
                {Service = game:GetService("StarterPack"), Name = "StarterPack"},
                {Service = game:GetService("StarterPlayer"), Name = "StarterPlayer"},
                {Service = game:GetService("SoundService"), Name = "SoundService"},
                {Service = game:GetService("Chat"), Name = "Chat"},
                {Service = game:GetService("CoreGui"), Name = "CoreGui"},
                {Service = game:GetService("CorePackages"), Name = "CorePackages"}
            }
            
            for _, svc in pairs(services) do
                if not getgenv().TYRANT.Active then break end
                getgenv().TYRANT.GUI.Status.Text = "SCANNING: " .. svc.Name .. "..."
                warn("Scanning service:", svc.Name) --// DEBUG
                TYRANT_SCAN(svc.Service, 0)
                wait(0.05)
            end
            
            local summary = string.format("✅ SCAN COMPLETE | Items: %d | Remotes: %d | Scripts: %d | Modules: %d | AntiCheat: %d", 
                getgenv().TYRANT.ItemCount, 
                #getgenv().TYRANT.Data.Remotes, 
                #getgenv().TYRANT.Data.Scripts, 
                #getgenv().TYRANT.Data.ModuleTables, 
                #getgenv().TYRANT.Data.AntiCheat
            )
            getgenv().TYRANT.GUI.Status.Text = summary
            warn(summary)
            
            TYRANT_REMOTE:Fire(getgenv().TYRANT.Data)
            
            StarterGui:SetCore("SendNotification", {
                Title = "🔥 SCAN FINISHED",
                Text = string.format("Found %d items across %d categories", getgenv().TYRANT.ItemCount, 5),
                Duration = 5
            })
        end
        wait(0.5)
    end
end)

--// === COPY ALL BUTTON (NOW COPIES EVERYTHING) ===
getgenv().TYRANT.GUI.CopyBTN.MouseButton1Click:Connect(function()
    local data = getgenv().TYRANT.Data
    if #data.Remotes == 0 and #data.Scripts == 0 and #data.ModuleTables == 0 then
        getgenv().TYRANT.GUI.Status.Text = "❌ NOTHING TO COPY! SCAN FIRST."
        return
    end
    
    getgenv().TYRANT.GUI.Status.Text = "📋 COMPILING FULL DUMP..."
    
    local fullDump = string.format("========== GAME DUMP | PlaceId: %d | %s ==========\n\n", game.PlaceId, os.date("%Y-%m-%d %H:%M:%S"))
    
    fullDump = fullDump .. string.format("--== REMOTES (%d) ==--\n", #data.Remotes)
    for _, item in ipairs(data.Remotes) do
        fullDump = fullDump .. string.format("[%s] %s\n", item.Type, item.Path)
    end
    
    fullDump = fullDump .. string.format("\n--== SCRIPTS (%d) ==--\n", #data.Scripts)
    for _, item in ipairs(data.Scripts) do
        fullDump = fullDump .. string.format("\n--// %s [%s]\n%s\n", item.Path, item.Type, item.Source or "-- No source")
    end
    
    fullDump = fullDump .. string.format("\n--== MODULES (%d) ==--\n", #data.ModuleTables)
    for _, item in ipairs(data.ModuleTables) do
        fullDump = fullDump .. string.format("\n--// %s\n%s\n", item.Path, item.Decompiled)
    end
    
    pcall(function()
        toclipboard(fullDump)
        writefile("Tyrant_FullDump_" .. game.PlaceId .. ".txt", fullDump)
        getgenv().TYRANT.GUI.Status.Text = "✅ EVERYTHING COPIED + SAVED TO FILE!"
    end)
end)

--// === DELETE BUTTON (RENAMED FROM NUKE) ===
getgenv().TYRANT.GUI.ClearBTN.MouseButton1Click:Connect(function()
    getgenv().TYRANT.Active = false
    getgenv().TYRANT.GUI.ScanBTN.BackgroundColor3 = Color3.fromRGB(0, 255, 0)
    getgenv().TYRANT.GUI.ScanBTN.Text = "SCAN"
    getgenv().TYRANT.Data = {Remotes={}, Scripts={}, ModuleTables={}, Tools={}, AntiCheat={}, Others={}, FullInstances={}}
    getgenv().TYRANT.ItemCount = 0
    for _, frame in pairs(getgenv().TYRANT.GUI.TabFrames) do
        for _, child in pairs(frame:GetChildren()) do
            if child:IsA("GuiObject") and child.Name ~= "UIListLayout" then child:Destroy() end
        end
    end
    getgenv().TYRANT.GUI.Status.Text = "💀 DATA DELETED"
    getgenv().TYRANT.GUI.Progress.Text = "Items: 0 | Current: None"
end)

--// === LIVE MONITORING ===
game.DescendantAdded:Connect(function(inst)
    if not getgenv().TYRANT.Active then return end
    wait(0.1)
    if inst:IsA("Folder") or inst.Parent == game then
        TYRANT_SCAN(inst, 0)
    elseif inst:IsA("RemoteEvent") or inst:IsA("RemoteFunction") or inst:IsA("UnreliableRemoteEvent") or inst:IsA("UnreliableRemoteFunction") then
        getgenv().TYRANT.ItemCount = getgenv().TYRANT.ItemCount + 1
        TYRANT_CREATE_ITEM(inst.Name, inst:GetFullName(), inst.ClassName, "LIVE", inst:GetFullName(), Color3.fromRGB(0,255,0), "REMOTES")
        warn("Late remote detected:", inst:GetFullName())
    end
end)

--// === MOBILE BUTTON ===
if UserInputService.TouchEnabled then
    local MobileBtn = Instance.new("TextButton")
    MobileBtn.Size = UDim2.new(0, 100, 0, 70)
    MobileBtn.Position = UDim2.new(1, -110, 1, -80)
    MobileBtn.BackgroundColor3 = Color3.fromRGB(255, 0, 0)
    MobileBtn.BackgroundTransparency = 0.2
    MobileBtn.Text = "TYRANT"
    MobileBtn.Font = Enum.Font.GothamBlack
    MobileBtn.TextSize = 16
    MobileBtn.TextColor3 = Color3.fromRGB(0, 0, 0)
    MobileBtn.Parent = (gethui and gethui()) or Players.LocalPlayer:WaitForChild("PlayerGui")
    MobileBtn.MouseButton1Click:Connect(function()
        getgenv().TYRANT.GUI.ScanBTN:FireSignal("MouseButton1Click")
    end)
end

StarterGui:SetCore("SendNotification", {
    Title = "🔥 TYRANT v5.1 ACTIVE",
    Text = "Press SCAN. Watch console (F9) for live logs.",
    Duration = 4
})
warn("TYRANT v5.1 LOADED | UI: FIXED | Logging: VERBOSE | Mode: EVERYTHING")
