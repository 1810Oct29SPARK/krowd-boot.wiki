This page will be useful for reporting and resolving known bugs:

In the file "AdminController.java", line 55, the method updateUser should not use the User entity directly as a parameter. Instead, you should use request body to load a User object from the client-side.
