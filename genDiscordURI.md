# genDiscordURI
This is utility function that generates server links for our 
discord in the future it can be extended to generate links for 
event and temporary servers. It's mostly to mitigate annoying
automated scrapping and spamming bots from getting the link. 
Returns the type DiscordURI which is just an abstraction of a string.

Example:
```jsx
  <SaferLink href={genDiscordURI('dg')}>
     Checkout The DG Discord
  </SaferLink>
```