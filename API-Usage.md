**Maven:**

    <repositories>
        <repository>
            <id>jitpack.io</id>
            <url>https://jitpack.io</url>
        </repository>
    </repositories>

    <dependencies>	
        <dependency>
            <groupId>com.github.NoScapeDev</groupId>
            <artifactId>TokenEconomy</artifactId>
            <version>VERSION</version>
        </dependency>
    <dependencies>

Version can be found on the latest releases [here](https://github.com/NoScapeDev/TokenEconomy/releases)
***

## How to access the api class?

**1.** You will need to get an instance to check if it's enabled and to access the class.

`private final TokensEconomy api = (TokensEconomy) Bukkit.getPluginManager().getPlugin("TokensEconomy");`

**2.** now you can access the api with:

`api#getTokenAPI() `

`Example: api.getTokenAPI().addTokens(OfflinePlayer..., 100);`

**3.** Make sure you set TokenEconomy either soft-depend or depend:


