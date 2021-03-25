

  <tr>
   <td>What happens
</p>
   </td>
   <td>When
</p>
   </td>
   <td>Who does it?
</p>
   </td>
   <td>Why?
</p>
   </td>
  </tr>
  <tr>
   <td>Create a Rocketchat user with Auth0 username
</p>
   </td>
   <td>On login
</p>
   </td>
   <td>Maybe at the user init code in the beginning of the webapp
</p>
   </td>
   <td>Figure out how the user exists in Rocketchat for the user to be added correctly to the channel.
</p>
   </td>
  </tr>
  <tr>
   <td>Create a Rocketchat channel for a class (session)
</p>
   </td>
   <td>On activate-session post
</p>
   </td>
   <td>Admin Console (util.py)
</p>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Add the user to the channel
</p>
   </td>
   <td>On Aula load
</p>
   </td>
   <td>The Aula component
</p>
   </td>