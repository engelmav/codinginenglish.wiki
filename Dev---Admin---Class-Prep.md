| What happens                                       | When                     | Who does it?                                               | Why?                                                                                            |
| -------------------------------------------------- | ------------------------ | ---------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| Create a Rocketchat user with Auth0 username

 | On login                 | Maybe at the user init code in the beginning of the webapp | Figure out how the user exists in Rocketchat for the user to be added correctly to the channel. |
| Create a Rocketchat channel for a class (session)  | On activate-session post | Admin Console (util.py)                                    |                                                                                                 |
| Add the user to the channel                        | On Aula load             | The Aula component                                         |                                                                                                 |