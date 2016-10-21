Feature : Login
Scenario : Valid login
	Given User is in home screen
	When Username and password given
	And SignIn button clicked
	Then Practice page can be selected
	
Scenario : Successful logout
	When user logout from application
	Then user cannot visit Practice page