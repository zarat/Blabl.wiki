This is a first POC protocol overview

- Session Initiation

  Client => test( test )

  Server => test( ServerPublicKey )

- Signup

  Client => signup( ServerPublicKey( Pass ) )

  Server => signup( OK )

  Server => login( OK )
                                      
- Login

  Client => login( ServerPublicKey( Pass ) )

  Server => login( OK )

- Flow

  Client => publickey( ClientPublicKey )

  Server => publickey( OK )

  CONVERSATION IS ENCRYPTED