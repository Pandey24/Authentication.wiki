### Interview questions
* Type of Auth in .net code
* can we use Header key base with jwt or add any custom value in header? how to handle
* what is Multifact Auth
* how to manage Authrization in .net core
* how to Generate token?
* after token expire how it works
* if i copy token and and request with same url, will it work, if yes how we restric this
* what is refress token how it works
* where we store jwt token (in client side)

[JWT Token](https://chatgpt.com/share/68d4ae8e-a914-8007-bc6a-c448ca5980c9)

***

## Authentication:

Authentication is the process of verifying the identity of a user or application trying to access the application/API.There are different authentication mechanisms you can use in .NET Core, such as: 

### Cookie Authentication:
Cookie-based authentication is a widely used method where **user credentials are stored in a secure cookie**.In .net core we use Ms Identity.

    services.AddAuthentication(CookieAuthenticationDefaults.AuthenticationScheme)
    .AddCookie(options =>
    {
        options.LoginPath = "/Account/Login";
        options.AccessDeniedPath = "/Account/AccessDenied";
    });

### Token-based Authentication:
#### JWT (JSON Web Tokens) Authentication:
JWT is a self-contained token format that can be used for securely transmitting information between parties.
JSON Web Tokens are a compact, URL-safe means of representing claims between two parties. 
They can be used for authenticating and authorizing users. 
JWTs are often used in stateless authentication scenarios where the server doesn't need to store user sessions.

     services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options =>
    {
        options.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateIssuer = true,
            ValidateAudience = true,
            ValidateLifetime = true,
            ValidateIssuerSigningKey = true,
            ValidIssuer = "your-issuer",
            ValidAudience = "your-audience",
            IssuerSigningKey = new SymmetricSecurityKey(Encoding.UTF8.GetBytes("your-secret-key"))
        };
    });

In the controller, protect the API with the [Authorize] attribute:

     [ApiController]
      [Route("api/[controller]")]
     public class SampleController : ControllerBase
       {
        [HttpGet]
       [Authorize]
      public IActionResult Get()
       {
        // Your API logic here
        }
     }


They consist of three parts: a header, a payload, and a signature. Here's an explanation of each part and an example of a JWT:
1. Header: The header typically consists of two parts: the type of the token (JWT) and the signing algorithm being used, such as HMAC SHA256 or RSA.
2. Payload: The payload contains claims. Claims are statements about an entity (typically, the user) and additional data. There are three types of claims: registered, public, and private claims.
Registered Claims: These are predefined claims with specific meanings, like "iss" for the issuer, "sub" for the subject, "exp" for expiration time, and more.
Public Claims: These are claims that can be defined and used by anyone but must be collision-resistant (i.e., avoid name clashes).
Private Claims: These claims are typically used to share information between parties that agree on using them.
3. Signature: The signature is used to verify that the sender of the JWT is who it says it is and to ensure that the message wasn't changed along the way. The signature is created using the header, payload, and a secret key (for HMAC) or a private key (for RSA).
Here's an example of a JWT:
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.
eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.
SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c


### OAuth Authentication:
Third-party authentication and authorization for allowing users to sign in with external accounts (e.g., Google, Facebook).

     services.AddAuthentication()
    .AddGoogle(options =>
    {
        options.ClientId = "your-client-id";
        options.ClientSecret = "your-client-secret";
    });

### OpenID Connect Authentication(OAuth 2.0):
OpenID Connect builds on top of OAuth 2.0 and provides user authentication and single sign-on (SSO) capabilities.

     services.AddAuthentication(OpenIdConnectDefaults.AuthenticationScheme)
    .AddOpenIdConnect(options =>
    {
        options.Authority = "https://your-identity-provider.com";
        options.ClientId = "your-client-id";
        options.ClientSecret = "your-client-secret";
    });
Example of Azure SSO
     services.AddAuthentication(OpenIdConnectDefaults.AuthenticationScheme)
                .AddMicrosoftIdentityWebApp(Configuration.GetSection("AzureAd"))
                    .EnableTokenAcquisitionToCallDownstreamApi(initialScopes)
                        //.AddMicrosoftGraph(Configuration.GetSection("DownstreamApi"))
                        .AddInMemoryTokenCaches();


### Custom Authentication:
we can create custom authentication methods by implementing our own authentication handler.

     services.AddAuthentication(CustomAuthenticationDefaults.AuthenticationScheme)
    .AddScheme<CustomAuthenticationOptions, CustomAuthenticationHandler>("CustomScheme", options => { });

### API Key Authentication:
Authenticate users or applications using API keys.
Example (Using a custom API key authentication):
     services.AddAuthentication()
    .AddApiKey(options =>
    {
        options.ApiKey = "your-api-key";
    });
### Windows Authentication:
Windows authentication allows users to log in with their Windows credentials.

     services.AddAuthentication(NegotiateDefaults.AuthenticationScheme)
    .AddNegotiate();

### What is Multi-factor (multi-cast) Authentication?

I think you mean Multi-Factor Authentication (MFA) (sometimes people call it multi-step or multi-layer authentication).

It means more than one authentication factor is required.

Example:

First factor → Something you know (Password, JWT, API Key).

Second factor → Something you have (OTP via SMS/Email/App, Authenticator code).

Optional third → Something you are (Biometric, fingerprint, face).

2. Flow for OTP-based authentication after first login

Step 1: User login (username/password or any auth)

Validate credentials.

If valid → mark user as "partially authenticated".

Redirect to OTP verification page.

Step 2: Generate OTP

Generate 6-digit random code.

Store in DB / cache (with expiry, e.g. 5 minutes).

Send via Email/SMS.

Step 3: Verify OTP

User enters OTP.

Validate OTP against DB/cache.

If valid → issue full authentication cookie (or JWT).

If invalid → reject and ask again.



### Authorization (Roles & Policies)
In ASP.NET Core, once authentication (who you are) is done, authorization (what you can access) comes into play.
🔑  1. Role-based Authorization

You assign roles (e.g., Admin, User, Manager) to users.

Check access using [Authorize(Roles="Admin")].

Works with Cookie, JWT, or any identity provider.

```
[Authorize(Roles = "Admin")]
public IActionResult AdminOnly()
{
    return Ok("You are an Admin!");
}

```
🔑 2. Policy-based Authorization

More flexible than role-based.

You define policies with requirements (claims, custom logic).

Used with [Authorize(Policy="MyPolicy")].

```
//register 
builder.Services.AddAuthorization(options =>
{
    options.AddPolicy("HRPolicy", policy =>
        policy.RequireClaim("Department", "HR"));
});

// in controller
[Authorize(Policy = "HRPolicy")]
public IActionResult HrSection()
{
    return Ok("Welcome HR!");
}


```
3. Custom Authorization (IAuthorizationHandler)

You create your own requirement and handler.

Good for complex business rules (e.g., "User must be resource owner")

```
public class MinimumAgeRequirement : IAuthorizationRequirement
{
    public int Age { get; }
    public MinimumAgeRequirement(int age) => Age = age;
}

public class MinimumAgeHandler : AuthorizationHandler<MinimumAgeRequirement>
{
    protected override Task HandleRequirementAsync(AuthorizationHandlerContext context,
        MinimumAgeRequirement requirement)
    {
        var birthDate = Convert.ToDateTime(context.User.FindFirst("BirthDate")?.Value);
        var age = DateTime.Today.Year - birthDate.Year;
        if (age >= requirement.Age)
        {
            context.Succeed(requirement);
        }
        return Task.CompletedTask;
    }
}

//Register 
builder.Services.AddAuthorization(options =>
{
    options.AddPolicy("AdultOnly", policy =>
        policy.Requirements.Add(new MinimumAgeRequirement(18)));
});

builder.Services.AddSingleton<IAuthorizationHandler, MinimumAgeHandler>();

[Authorize(Policy = "AdultOnly")]
public IActionResult AdultArea()
{
    return Ok("You are 18+");
}

```
*  Role-based authorization works by checking the role claim in the authenticated user.

* You don’t register roles globally in the app — you just issue them as claims.

* With JWT → include "role" claim in the token.

* With Cookie → add ClaimTypes.Role when creating the ClaimsPrincipal.

* With Identity → it automatically manages roles & claims via DB.