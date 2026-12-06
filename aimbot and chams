local Players = game:GetService("Players")
local UIS = game:GetService("UserInputService")
local RunService = game:GetService("RunService")

local LP = Players.LocalPlayer

-- SETTINGS
local PC_AIM = true
local ALWAYS_AIM = false
local CHAMS = true
local RMB_HELD = false

local PC_SMOOTHNESS = 2
local ALWAYS_SMOOTHNESS = 2

local MIN_SMOOTHNESS = 1
local MAX_SMOOTHNESS = 10
local AIM_FOV = 250

local WHITE = Color3.fromRGB(255,255,255)
local RED = Color3.fromRGB(255,35,45)

local tracked = {}

-- GUI SETUP
local Gui = Instance.new("ScreenGui")
Gui.Name = "MadeByKlavier"
Gui.ResetOnSpawn = false
Gui.Parent = LP:WaitForChild("PlayerGui")

local Main = Instance.new("Frame")
Main.Name = "Main"
Main.Size = UDim2.fromOffset(265,305)
Main.Position = UDim2.new(0,25,0.4,0)
Main.BackgroundColor3 = Color3.fromRGB(15,15,19)
Main.BorderSizePixel = 0
Main.Active = true
Main.Parent = Gui

Instance.new("UICorner",Main).CornerRadius = UDim.new(0,12)

local MainStroke = Instance.new("UIStroke")
MainStroke.Color = Color3.fromRGB(175,35,45)
MainStroke.Thickness = 1.5
MainStroke.Parent = Main

local Gradient = Instance.new("UIGradient")
Gradient.Color = ColorSequence.new({
    ColorSequenceKeypoint.new(0,Color3.fromRGB(29,17,22)),
    ColorSequenceKeypoint.new(1,Color3.fromRGB(12,12,16))
})
Gradient.Rotation = 90
Gradient.Parent = Main

-- HEADER
local Header = Instance.new("Frame")
Header.Size = UDim2.new(1,0,0,62)
Header.BackgroundTransparency = 1
Header.Parent = Main

local Title = Instance.new("TextLabel")
Title.Position = UDim2.fromOffset(15,8)
Title.Size = UDim2.new(1,-30,0,40)
Title.BackgroundTransparency = 1
Title.Text = "made by klavier"
Title.TextColor3 = WHITE
Title.Font = Enum.Font.GothamBlack
Title.TextSize = 21
Title.TextXAlignment = Enum.TextXAlignment.Left
Title.Parent = Header

local Accent = Instance.new("Frame")
Accent.Position = UDim2.fromOffset(14,54)
Accent.Size = UDim2.new(1,-28,0,2)
Accent.BackgroundColor3 = Color3.fromRGB(175,35,45)
Accent.BorderSizePixel = 0
Accent.Parent = Header

-- BUTTON CREATION
local function makeButton(y,title)
    local button = Instance.new("TextButton")
    button.Position = UDim2.fromOffset(12,y)
    button.Size = UDim2.new(1,-24,0,40)
    button.BackgroundColor3 = Color3.fromRGB(32,30,35)
    button.Text = ""
    button.AutoButtonColor = true
    button.Parent = Main

    Instance.new("UICorner",button).CornerRadius =
        UDim.new(0,8)

    local stroke = Instance.new("UIStroke")
    stroke.Color = Color3.fromRGB(65,55,62)
    stroke.Thickness = 1
    stroke.Parent = button

    local name = Instance.new("TextLabel")
    name.Position = UDim2.fromOffset(12,0)
    name.Size = UDim2.new(1,-85,1,0)
    name.BackgroundTransparency = 1
    name.Text = title
    name.TextColor3 = WHITE
    name.Font = Enum.Font.GothamBold
    name.TextSize = 13
    name.TextXAlignment = Enum.TextXAlignment.Left
    name.Parent = button

    local status = Instance.new("TextLabel")
    status.Position = UDim2.new(1,-70,0,0)
    status.Size = UDim2.fromOffset(58,40)
    status.BackgroundTransparency = 1
    status.Font = Enum.Font.GothamBold
    status.TextSize = 11
    status.Parent = button

    return button,status
end

-- FEATURE BUTTONS
local PCButton,PCStatus =
    makeButton(70,"Aimbot")

local AlwaysButton,AlwaysStatus =
    makeButton(155,"Aimbot (ALWAYS ON)")

local ChamsButton,ChamsStatus =
    makeButton(250,"Chams")

-- SMOOTHNESS SLIDERS
local function createSlider(y,initialValue,onChange)

    local holder = Instance.new("Frame")
    holder.Position = UDim2.fromOffset(17,y)
    holder.Size = UDim2.new(1,-34,0,32)
    holder.BackgroundTransparency = 1
    holder.Parent = Main

    local label = Instance.new("TextLabel")
    label.Size = UDim2.new(1,-50,0,15)
    label.BackgroundTransparency = 1
    label.Text = "SMOOTHNESS"
    label.TextColor3 = Color3.fromRGB(190,185,195)
    label.Font = Enum.Font.GothamBold
    label.TextSize = 9
    label.TextXAlignment = Enum.TextXAlignment.Left
    label.Parent = holder

    local valueLabel = Instance.new("TextLabel")
    valueLabel.Position = UDim2.new(1,-45,0,0)
    valueLabel.Size = UDim2.fromOffset(45,15)
    valueLabel.BackgroundTransparency = 1
    valueLabel.TextColor3 = Color3.fromRGB(255,90,100)
    valueLabel.Font = Enum.Font.GothamBold
    valueLabel.TextSize = 10
    valueLabel.Parent = holder

    local hitbox = Instance.new("Frame")
    hitbox.Position = UDim2.fromOffset(0,17)
    hitbox.Size = UDim2.new(1,0,0,15)
    hitbox.BackgroundTransparency = 1
    hitbox.Active = true
    hitbox.Parent = holder

    local track = Instance.new("Frame")
    track.Position = UDim2.new(0,0,0.5,-3)
    track.Size = UDim2.new(1,0,0,6)
    track.BackgroundColor3 = Color3.fromRGB(55,50,58)
    track.BorderSizePixel = 0
    track.Parent = hitbox

    Instance.new("UICorner",track).CornerRadius =
        UDim.new(1,0)

    local fill = Instance.new("Frame")
    fill.Size = UDim2.new(0,0,1,0)
    fill.BackgroundColor3 = Color3.fromRGB(190,40,55)
    fill.BorderSizePixel = 0
    fill.Parent = track

    Instance.new("UICorner",fill).CornerRadius =
        UDim.new(1,0)

    local knob = Instance.new("TextButton")
    knob.Size = UDim2.fromOffset(14,14)
    knob.Position = UDim2.new(0,-7,0.5,-7)
    knob.BackgroundColor3 = WHITE
    knob.Text = ""
    knob.AutoButtonColor = false
    knob.Parent = hitbox

    Instance.new("UICorner",knob).CornerRadius =
        UDim.new(1,0)

    local knobStroke = Instance.new("UIStroke")
    knobStroke.Color = Color3.fromRGB(190,40,55)
    knobStroke.Thickness = 2
    knobStroke.Parent = knob

    local value = initialValue
    local dragging = false

    local function refreshSlider()
        local percent =
            (value-MIN_SMOOTHNESS) /
            (MAX_SMOOTHNESS-MIN_SMOOTHNESS)

        fill.Size = UDim2.new(percent,0,1,0)
        knob.Position = UDim2.new(percent,-7,0.5,-7)

        valueLabel.Text = tostring(value).."/10"

        onChange(value)
    end

    local function setFromX(x)
        local width = track.AbsoluteSize.X
        if width <= 0 then return end

        local percent = math.clamp(
            (x-track.AbsolutePosition.X)/width,
            0,1
        )

        value = math.clamp(
            math.floor(
                MIN_SMOOTHNESS +
                percent*(MAX_SMOOTHNESS-MIN_SMOOTHNESS)+0.5
            ),
            MIN_SMOOTHNESS,
            MAX_SMOOTHNESS
        )

        refreshSlider()
    end

    local function beginDrag(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1
            or input.UserInputType == Enum.UserInputType.Touch then

            dragging = true
            setFromX(input.Position.X)
        end
    end

    hitbox.InputBegan:Connect(beginDrag)
    knob.InputBegan:Connect(beginDrag)

    UIS.InputChanged:Connect(function(input)
        if dragging and (
            input.UserInputType == Enum.UserInputType.MouseMovement
            or input.UserInputType == Enum.UserInputType.Touch
        ) then
            setFromX(input.Position.X)
        end
    end)

    UIS.InputEnded:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1
            or input.UserInputType == Enum.UserInputType.Touch then

            dragging = false
        end
    end)

    refreshSlider()

    return refreshSlider
end

-- PC SMOOTHNESS
local refreshPCSlider = createSlider(
    113,
    PC_SMOOTHNESS,
    function(v)
        PC_SMOOTHNESS = v
    end
)

-- ALWAYS ON SMOOTHNESS
local refreshAlwaysSlider = createSlider(
    198,
    ALWAYS_SMOOTHNESS,
    function(v)
        ALWAYS_SMOOTHNESS = v
    end
)

-- REFRESH GUI
local function refresh()
    local settings = {
        {PCButton,PCStatus,PC_AIM},
        {AlwaysButton,AlwaysStatus,ALWAYS_AIM},
        {ChamsButton,ChamsStatus,CHAMS}
    }

    for _,v in ipairs(settings) do
        local button = v[1]
        local status = v[2]
        local enabled = v[3]

        status.Text = enabled and "ON" or "OFF"

        status.TextColor3 = enabled
            and Color3.fromRGB(255,75,85)
            or Color3.fromRGB(135,135,140)

        button.BackgroundColor3 = enabled
            and Color3.fromRGB(55,27,34)
            or Color3.fromRGB(32,30,35)
    end
end

PCButton.Activated:Connect(function()
    PC_AIM = not PC_AIM

    if not PC_AIM then
        RMB_HELD = false
    end

    refresh()
end)

AlwaysButton.Activated:Connect(function()
    ALWAYS_AIM = not ALWAYS_AIM
    refresh()
end)

ChamsButton.Activated:Connect(function()
    CHAMS = not CHAMS
    refresh()
end)

-- RIGHT SHIFT GUI OPEN/CLOSE
UIS.InputBegan:Connect(function(input)
    if input.KeyCode == Enum.KeyCode.RightShift then
        Gui.Enabled = not Gui.Enabled
    end
end)

-- DRAGGABLE GUI
local dragging = false
local dragStart
local startPosition

Header.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1
        or input.UserInputType == Enum.UserInputType.Touch then

        dragging = true
        dragStart = input.Position
        startPosition = Main.Position
    end
end)

UIS.InputChanged:Connect(function(input)
    if dragging and (
        input.UserInputType == Enum.UserInputType.MouseMovement
        or input.UserInputType == Enum.UserInputType.Touch
    ) then

        local delta = input.Position-dragStart

        Main.Position = UDim2.new(
            startPosition.X.Scale,
            startPosition.X.Offset+delta.X,
            startPosition.Y.Scale,
            startPosition.Y.Offset+delta.Y
        )
    end
end)

UIS.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1
        or input.UserInputType == Enum.UserInputType.Touch then

        dragging = false
    end
end)

-- ITEM DETECTION
local ATTRIBUTES = {
    "HasGun","HasProp","HasWeapon",
    "IsShooter","HoldingGun","HoldingProp",
    "HoldingItem","IsGun","IsProp",
    "IsWeapon","HasItem"
}

local KEYWORDS = {
    "gun","prop","weapon","pistol",
    "rifle","shotgun","revolver",
    "sniper","knife","sword","firearm"
}

local function markedObject(obj)
    for _,attribute in ipairs(ATTRIBUTES) do
        if obj:GetAttribute(attribute) == true then
            return true
        end
    end

    local name = string.lower(obj.Name)

    for _,word in ipairs(KEYWORDS) do
        if string.find(name,word,1,true) then
            return true
        end
    end

    if obj:IsA("BoolValue") then
        for _,attribute in ipairs(ATTRIBUTES) do
            if string.lower(obj.Name) == string.lower(attribute)
                and obj.Value == true then

                return true
            end
        end
    end

    return obj:IsA("Tool")
end

local function hasSpecialItem(player)
    local containers = {player}

    if player.Character then
        table.insert(containers,player.Character)
    end

    local backpack = player:FindFirstChildOfClass("Backpack")

    if backpack then
        table.insert(containers,backpack)
    end

    for _,container in ipairs(containers) do
        if markedObject(container) then
            return true
        end

        for _,obj in ipairs(container:GetDescendants()) do
            if markedObject(obj) then
                return true
            end
        end
    end

    return false
end

-- CHAMS
local function updateChams(player)
    if player == LP then return end

    local character = player.Character
    if not character then return end

    local highlight = tracked[player]

    if not CHAMS then
        if highlight then
            highlight:Destroy()
            tracked[player] = nil
        end
        return
    end

    if not highlight or highlight.Parent ~= character then
        if highlight then
            highlight:Destroy()
        end

        highlight = Instance.new("Highlight")
        highlight.Name = "KlavierPlayerChams"
        highlight.Adornee = character

        highlight.DepthMode =
            Enum.HighlightDepthMode.AlwaysOnTop

        highlight.FillTransparency = 1
        highlight.OutlineTransparency = 0
        highlight.Parent = character

        tracked[player] = highlight
    end

    highlight.OutlineColor =
        hasSpecialItem(player) and RED or WHITE
end

local function setupPlayer(player)
    player.CharacterAdded:Connect(function()
        task.wait(0.3)
        updateChams(player)
    end)

    if player.Character then
        updateChams(player)
    end
end

for _,player in ipairs(Players:GetPlayers()) do
    setupPlayer(player)
end

Players.PlayerAdded:Connect(setupPlayer)

Players.PlayerRemoving:Connect(function(player)
    local highlight = tracked[player]

    if highlight then
        highlight:Destroy()
    end

    tracked[player] = nil
end)

-- RIGHT MOUSE BUTTON
UIS.InputBegan:Connect(function(input)
    if input.UserInputType ==
        Enum.UserInputType.MouseButton2 then

        RMB_HELD = true
    end
end)

UIS.InputEnded:Connect(function(input)
    if input.UserInputType ==
        Enum.UserInputType.MouseButton2 then

        RMB_HELD = false
    end
end)

UIS.WindowFocusReleased:Connect(function()
    RMB_HELD = false
end)

-- AIM TARGET DETECTION
local function getTarget()
    local camera = workspace.CurrentCamera

    if not camera then return nil end

    local center = camera.ViewportSize/2
    local closest = nil
    local shortest = AIM_FOV

    local params = RaycastParams.new()
    params.FilterType = Enum.RaycastFilterType.Exclude
    params.FilterDescendantsInstances = {
        LP.Character
    }

    for _,player in ipairs(Players:GetPlayers()) do
        if player ~= LP then
            local character = player.Character

            local humanoid = character and
                character:FindFirstChildOfClass("Humanoid")

            local head = character and
                character:FindFirstChild("Head")

            if humanoid and humanoid.Health > 0 and head then
                local pos,visible =
                    camera:WorldToViewportPoint(head.Position)

                if visible and pos.Z > 0 then
                    local distance = (
                        Vector2.new(pos.X,pos.Y)-center
                    ).Magnitude

                    if distance < shortest then
                        local direction =
                            head.Position-camera.CFrame.Position

                        local hit = workspace:Raycast(
                            camera.CFrame.Position,
                            direction,
                            params
                        )

                        if hit and hit.Instance:IsDescendantOf(character) then
                            closest = head
                            shortest = distance
                        end
                    end
                end
            end
        end
    end

    return closest
end

-- MAIN LOOP
local elapsed = 0

RunService:BindToRenderStep(
    "KlavierAimAndChams",
    Enum.RenderPriority.Camera.Value+1,
    function(dt)

        elapsed += dt

        if elapsed >= 0.3 then
            elapsed = 0

            for _,player in ipairs(Players:GetPlayers()) do
                updateChams(player)
            end
        end

        -- SELECT AIMBOT MODE AND ITS OWN SMOOTHNESS
        local active = false
        local selectedSmoothness = PC_SMOOTHNESS

        if PC_AIM and RMB_HELD then
            active = true
            selectedSmoothness = PC_SMOOTHNESS
        elseif ALWAYS_AIM then
            active = true
            selectedSmoothness = ALWAYS_SMOOTHNESS
        end

        if not active then return end

        local camera = workspace.CurrentCamera
        if not camera then return end

        local target = getTarget()
        if not target then return end

        local destination = CFrame.lookAt(
            camera.CFrame.Position,
            target.Position
        )

        -- HIGHER SMOOTHNESS = SLOWER, SMOOTHER AIMING
        local aimSpeed = 24 / selectedSmoothness
        local alpha = 1-math.exp(-aimSpeed*dt)

        camera.CFrame = camera.CFrame:Lerp(
            destination,
            alpha
        )
    end
)

refresh()

print("MADE BY KLAVIER - LOADED")
