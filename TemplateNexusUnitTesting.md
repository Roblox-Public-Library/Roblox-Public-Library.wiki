# Template and API for Nexus Unit Testing

In a ModuleScript...
```lua
local Nexus = require("NexusUnitTesting")


Nexus:RegisterUnitTest("One-off test", function(t) -- t:UnitTest (see below)
	t:AssertEquals("expected", "actual", "msg")
end)


local multiCaseTest = Nexus.UnitTest.new("name")
multiCaseTest:RegisterUnitTest("case", function(t) end)


Nexus:RegisterUnitTest(Nexus.UnitTest.new("One-off SetupTeardownTest")
	:SetSetup(function(self) end)
	:SetRun(function(self) end)
	:SetTeardown(function(self) end))

-- Note: you can use any of the above `Set__` functions or omit them.
-- As demonstrated above, RegisterUnitTest has two ways of calling it:
--	RegisterUnitTest(name, runFunction)  -- Note: this only produces tests of class UnitTest, so never use this if using an inherited UnitTest class (like SetupTeardownTests below)
--	RegisterUnitTest(unitTest)


local SetupTeardownTests = Nexus.UnitTest:Extend()
-- Optional --
SetupTeardownTests:SetClassName("SetupTeardownTests")
function SetupTeardownTests:__new(name)
	self:InitializeSuper(name)
	-- custom initialization here
end
-- End of Optional --
function SetupTeardownTests:Setup()
	self.Obj = Instance.new("Part")
end
function SetupTeardownTests:Teardown()
	self.Obj:Destroy()
end
SetupTeardownTests:RegisterUnitTest(SetupTeardownTests.new("name")
	:SetRun(function(t) end))


--[[UnitTest API
UnitTest:Pass(Reason)
UnitTest:Fail(Reason)
UnitTest:Skip(Reason)
UnitTest:Assert(Function, Message)
UnitTest:AssertEquals(ExpectedObject, ActualObject, Message)
UnitTest:AssertNotEquals(ExpectedObject, ActualObject, Message)
UnitTest:AssertSame(ExpectedObject, ActualObject, Message)
UnitTest:AssertNotSame(ExpectedObject, ActualObject, Message)
UnitTest:AssertClose(ExpectedObject, ActualObject, Epsilon, Message)
UnitTest:AssertNotClose(ExpectedObject, ActualObject, Epsilon, Message)
UnitTest:AssertFalse(ActualObject, Message)
UnitTest:AssertTrue(ActualObject, Message)
UnitTest:AssertNil(ActualObject, Message)
UnitTest:AssertNotNil(ActualObject, Message)
UnitTest:AssertErrors(Function, Message)

Technically you can also do...
UnitTest:SetEnvironmentOverride("key", "value") -- this creates a global variable `key` set to "value" in the `run` function
... however, it's rare for this to be useful given that we don't want anything to appear in Script Analysis.
]]

return true -- Final line of ModuleScript
```