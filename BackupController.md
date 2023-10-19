As part of both `convert` and `analyze` convert2rhel will make changes to the system.  For everything in analyze and for as much as possible in convert, convert2rhel will attempt to record the state from before the changes were made and rollback to that previous state in case of problems.  To aid in that, we have a `backup.BackupController` class where we can store the old state, make the changes, and then revert back later.

# RestorableChanges

For every type of state that we change, we need to create a subclass of `backup.RestorableChange`.  Whenever possible, we try to reuse a `RestorableChange` written for one section of code with a `RestorableChange` that does the same thing in another section.  For instance, placing TLS certificates on the system is similar no matter what the certificate is.  So we have one `cert.Cert` class which can be used from multiple places to save the present state of the certificates and roll back to that if we need to.

## RestorableChange API

Each `RestorableChange` class needs to implement three methods:
* `__init__()` needs to take all of the parameters necessary for the other two methods to execute and save that information into instance variables if necessary.
* `enable()` will be called when the change is added to the `BackupController`.  It needs to 
  `enable()` takes no parameters.  Anything it needs to know must be passed to `__init__()`.

* `restore()` will be called when the change is started.
  It takes no parameters.

Each method should call the parent class's method via `super()`.

# The BackupController

## Basic Concept

The BackupController is a stack.  As new changes are made, you need to instantiate a `RestorableChange` and then push it onto the stack.
 

# Usage