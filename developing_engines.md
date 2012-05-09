# Tank Engines

## Testing Framework

### Directory Structure
Engine tests should live a directory named "tests" at the root of the engine. Tests for apps 
associated with the engine should live in "tests" directories in the individual app's roots.


### Tank Tests Base Module

The module tank_test.tank_test_base is provided as a base for writing tank related tests. It 
provides functionality for setting up a tank compatible test project in a temporary location. 
Both the class TankTestBase and the method setUpModule should be used in setting up a test base 
class for your engine. This module uses the packages mock and unittest2, so these should be 
available in your python path.


### Engine Base Test Class

An engine is expected to provide a Base class for tests. This base class is responsible for 
setting up and instantiating an instance of the engine for use in tests. If the engine or it's 
apps involve simple gui code such as dialogs, this would be a good place to set up mocking 
behavior to handle them. This class should inherit from the tank_test.tank_test_base.TankTestsBase 
and call it's setup during the setUp method. This class should not contain tests itself, but rather 
be inherited from by the test case classes for the engine and it's apps.


    :::python
        from tank_test.tank_test_base import TankTestBase, setUpModule
        
        class MayaEngineTestBase(TankTestBase):
            def setUp(self):
                super(MayaEngineTestBase, self).setUp()
                self.mock_dialogs()
                self.engine = self.start_engine()
        
