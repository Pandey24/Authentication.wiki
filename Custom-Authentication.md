## Custom Authentication:
Custom authentication in ASP.NET Core allows you to implement your own authentication method tailored to your application's specific requirements. Below is a step-by-step guide on how to use custom authentication in ASP.NET Core:

**Step 1: Create a Custom Authentication Options Class**

Create a class to hold the configuration options for your custom authentication. This class should inherit from AuthenticationSchemeOptions.

     public class CustomAuthenticationOptions : AuthenticationSchemeOptions
     {
    // Add any custom configuration properties you need.
     }

**Step 2: Create a Custom Authentication Handler**

You need to create a custom authentication handler by implementing the AuthenticationHandler<TOptions> class, where TOptions is a class that holds the configuration options for your custom authentication. This handler will perform the authentication logic.

     public class CustomAuthenticationHandler : AuthenticationHandler<CustomAuthenticationOptions>
      {
    public CustomAuthenticationHandler(
        IOptionsMonitor<CustomAuthenticationOptions> options,
        ILoggerFactory logger,
        UrlEncoder encoder,
        ISystemClock clock)
        : base(options, logger, encoder, clock) { }

    protected override async Task<AuthenticateResult> HandleAuthenticateAsync()
    {
        // Implement your custom authentication logic here.
        // Return AuthenticateResult.Success if authentication succeeds.

        // Example: Check for a custom token in the request header.
        if (Request.Headers.TryGetValue("X-Custom-Token", out var token))
        {
            if (IsValidToken(token))
            {
                var identity = new ClaimsIdentity(new[] { new Claim(ClaimTypes.Name, "username") }, Scheme.Name);
                var principal = new ClaimsPrincipal(identity);
                var ticket = new AuthenticationTicket(principal, Scheme.Name);
                return AuthenticateResult.Success(ticket);
            }
        }

        return AuthenticateResult.Fail("Invalid custom token.");
    }
    }



**Step 3: Register Your Custom Authentication**
In the Startup.cs file, register your custom authentication handler and configure it with any options you require.

        public void ConfigureServices(IServiceCollection services)
         {
    // Add other services...

    services.AddAuthentication(CustomAuthenticationDefaults.AuthenticationScheme)
        .AddScheme<CustomAuthenticationOptions, CustomAuthenticationHandler>(
            CustomAuthenticationDefaults.AuthenticationScheme, options => { });
        }

    public void Configure(IApplicationBuilder app, IWebHostEnvironment env)
    {
      // Add other middleware...

    app.UseAuthentication();
    app.UseAuthorization();
     }

**Step 4: Implement Authentication Logic**

In the HandleAuthenticateAsync method of your custom authentication handler, implement the authentication logic. You can check headers, cookies, tokens, or any other method that suits your application's needs. If the authentication succeeds, return AuthenticateResult.Success with the user's claims. If it fails, return AuthenticateResult.Fail with an optional failure message.

**Step 5: Protect Your Routes**

You can protect routes or controllers using your custom authentication method by applying the [Authorize] attribute with the scheme name:

     [Authorize(AuthenticationSchemes = CustomAuthenticationDefaults.AuthenticationScheme)]
      public IActionResult SecureAction()
        {
              // This action requires custom authentication.
           }

