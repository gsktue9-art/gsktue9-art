-- Auto Boost Hub (Studio-safe)

local Players = game:GetService("Players")
local player = Players.LocalPlayer

local BOOST_SPEED = 300
local NORMAL_SPEED = 190

local Hub = {}
Hub.CurrentSeat = nil

function Hub:GetPlayerSeat(character)
	for _, v in pairs(workspace:GetDescendants()) do
		if v:IsA("VehicleSeat") and v.Occupant then
			if v.Occupant.Parent == character then
				return v
			end
		end
	end
end

function Hub:SetupSeat(seat)
	if self.CurrentSeat == seat then return end
	self.CurrentSeat = seat

	seat:GetPropertyChangedSignal("Occupant"):Connect(function()
		if seat.Occupant then
			seat.MaxSpeed = BOOST_SPEED
		else
			seat.MaxSpeed = NORMAL_SPEED
			self.CurrentSeat = nil
		end
	end)
end

function Hub:OnCharacter(character)
	task.wait(1)
	local seat = self:GetPlayerSeat(character)
	if seat then
		self:SetupSeat(seat)
	end
end

function Hub:Start()
	if player.Character then
		self:OnCharacter(player.Character)
	end

	player.CharacterAdded:Connect(function(char)
		self:OnCharacter(char)
	end)
end

Hub:Start()
