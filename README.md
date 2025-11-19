# lab-11-template-design-pattern-with-default-interface
## JAVA INTERFACE DEFAULT METHODS
DEFAULT METHODS ENABLE YOU TO ADD NEW FUNCTIONALITY TO THE INTERFACES OF YOUR LIBRARIES AND ENSURE BINARY COMPATIBILITY WITH CODE WRITTEN FOR OLDER VERSIONS OF THOSE INTERFACES.
Default methods allow you to add functionality in a way that follows the open-closed principle. All the classes will be open to extension as the default method will be appended their functionality unless they already implemented them in which case the class is closed to modification and will just ignore the default method and utilize the existing subclass method. 
## BENEFITS AND RISKS OF METHODS
Pros
-	 Since Order is now an interface, MaintenanceOrder can implement more interfaces and can inherit a different class if needed.
-	Interfaces create lighter coupling than abstract classes.
Cons
-	The subclass MaintenanceOrder can still override the method PlaceOrder() which might introduce hard to find bugs.
-	Since default methods are not common, a client might not expect an interface to add actual implementation to the subclass which can cause confusion.
