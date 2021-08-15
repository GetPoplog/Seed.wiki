The main development work of Poplog predates the popularity of unit-testing frameworks. One of the challenges in putting unit testing into Poplog is the absence of any distinct 'compilation' phase in Poplog's workflow and hence no natural place to add testing hooks. Also it should always be possible to compile code that has unit tests without any overhead. This note describes a design that overcomes these challenges.

# uses-unittest TESTS.p

The key idea is to separate unit-tests for a file SOURCE.p into another file (say) TESTS.p. When we compile SOURCE.p the only action taken is to register the link between SOURCE.p and TESTS.p. 

# pop_debugging

