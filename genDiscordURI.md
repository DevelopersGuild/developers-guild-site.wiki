# genDiscordURI
This is a utility function that generates server links for our discord. In the future, it can be extended to create links for event and temporary servers. It's mostly to mitigate annoying automated scrapping and spamming bots from getting the link. Returns the type DiscordURI, which is just an abstraction of a string. DO NOT USE WITH [SaferLink](https://github.com/DevelopersGuild/developers-guild-site/wiki/SaferLink) or a [Link](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/a) tag; it's useless since build tools will use the generated string. This should only be used with [goURI](https://github.com/DevelopersGuild/developers-guild-site/wiki/goURI).

Example:
```jsx
           <Button onClick={() => goURI(genDiscordURI('dg'))} color={Colors.STRONG_BLUE}>Join Our Discord!</Button>
```