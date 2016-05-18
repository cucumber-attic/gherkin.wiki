Scenario : New data file should get created on performing FT after relinking the account
  Given : App is installed 
  And User has unlinked the account 
  And User is on Welcome or Get started screen 
  When User sign in And complete the sign up process 
  And upload/download a file 
  Then New data file should not created 
  And recent upload /download logline should get captured 