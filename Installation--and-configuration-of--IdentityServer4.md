1.   add IentityServer4 package to your solution
2. configure your project to use identityserver 
   in ConfigurationService methode add  services.AddIdentityServer();
   now w'll add clients ,apiRessource adn identityRessource to our server by usinf a local file later we w'll use a database 
   store for that.
   so w'll add a Config.cs file to our project

   *  configure our project to use this ressource: 
     
    `services.AddIdentityServer()`
                `.AddInMemoryClients(Config.Clients)`
                `.AddInMemoryApiResources(Config.Apis)`
                `.AddInMemoryIdentityResources(Config.Ids);`
   *  add the IdentityServer middelWare to Configure methode in our startup.cs
        `app.UseIdentityServer();`