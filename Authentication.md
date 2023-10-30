## Authentication:
Authentication is the process of verifying the identity of a user or application trying to access the API.here are different authentication mechanisms you can use in .NET Core, such as: 

### 1.Token-based Authentication:
General Concept: Token-based authentication is a broader concept that involves using tokens for authenticating users or systems. These tokens can be of various types, including JWTs, OAuth tokens, API keys, and more.
####   1.1. JWT (JSON Web Tokens) Authentication:
JSON Web Tokens are a compact, URL-safe means of representing claims between two parties. They can be used for authenticating and authorizing users. 
JWTs are often used in stateless authentication scenarios where the server doesn't need to store user sessions.
They consist of three parts: a header, a payload, and a signature. Here's an explanation of each part and an example of a JWT:

**1. Header**: The header typically consists of two parts: the type of the token (JWT) and the signing algorithm being used, such as HMAC SHA256 or RSA.

**2. Payload:** The payload contains claims. Claims are statements about an entity (typically, the user) and additional data. There are three types of claims: registered, public, and private claims.

Registered Claims: These are predefined claims with specific meanings, like "iss" for the issuer, "sub" for the subject, "exp" for expiration time, and more.

Public Claims: These are claims that can be defined and used by anyone but must be collision-resistant (i.e., avoid name clashes).

Private Claims: These claims are typically used to share information between parties that agree on using them.

**3. Signature:** The signature is used to verify that the sender of the JWT is who it says it is and to ensure that the message wasn't changed along the way. The signature is created using the header, payload, and a secret key (for HMAC) or a private key (for RSA).

Here's an example of a JWT:

`eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.`
`eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.`
`SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c`

In Startup.cs, ConfigureServices method:
`services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)`
    `.AddJwtBearer(options =>`
    `{`
        `options.TokenValidationParameters = new TokenValidationParameters`
        `{`
            `ValidateIssuer = true,`
            `ValidateAudience = true,`
            `ValidateIssuerSigningKey = true,`
            `ValidIssuer = "your-issuer",`
            `ValidAudience = "your-audience",`
            `IssuerSigningKey = new SymmetricSecurityKey(Encoding.UTF8.GetBytes("your-secret-key"))`
        `};`
    `});`

 In the controller, protect the API with the [Authorize] attribute:
`[ApiController]`
`[Route("api/[controller]")]`
`public class SampleController : ControllerBase`
`{`
    `[HttpGet]`
    `[Authorize]`
    `public IActionResult Get()`
    `{`
        `// Your API logic here`
    `}`
`}`


#### 1.2 . OAuth Authentication:
OAuth is an open standard for authorization. Third-party authentication and authorization for allowing users to sign in with external accounts (e.g., Google, Facebook).
`services.AddAuthentication()
    .AddOAuth("GitHub", "GitHub", options =>
    {
        options.ClientId = Configuration["GitHub:ClientId"];
        options.ClientSecret = Configuration["GitHub:ClientSecret"];
        options.CallbackPath = new PathString("/signin-github");
        options.AuthorizationEndpoint = "https://github.com/login/oauth/authorize";
        options.TokenEndpoint = "https://github.com/login/oauth/access_token";
        options.UserInformationEndpoint = "https://api.github.com/user";
    });

`
**Bearer Tokens**: 
Bearer tokens are a type of token that is sent with each API request to authenticate the client. They are commonly used in OAuth 2.0 for resource access. Bearer tokens are self-contained and do not require the server to maintain session state.
**API Keys: **
API keys are simple tokens, usually long alphanumeric strings, used to authenticate clients (applications) to access APIs. They are often used in scenarios where public access to an API is permitted, but some form of identification and rate limiting is required.

### Identity Authentication:
ASP.NET Identity: This is a membership system that provides authentication, authorization, and user account management functionality. It is commonly used for building web applications with user accounts.

`services.AddIdentity<IdentityUser, IdentityRole>()
    .AddEntityFrameworkStores<ApplicationDbContext>();
`

###  Cookie Authentication:
Cookie authentication involves issuing a cookie to the client after successful login. The cookie contains an authentication token that the server can use to validate subsequent requests.
Traditional session-based authentication for web applications. Useful for applications that require user sessions and server-side state.

`services.AddAuthentication(CookieAuthenticationDefaults.AuthenticationScheme)
    .AddCookie(options =>
    {
        options.LoginPath = "/Account/Login";
        options.AccessDeniedPath = "/Account/AccessDenied";
    });
`

### Windows Authentication:
Windows authentication uses the user's Windows credentials to authenticate. It's commonly used in intranet scenarios where clients and the server are within the same Windows domain.

`services.AddAuthentication(NegotiateDefaults.AuthenticationScheme)
    .AddNegotiate();
`
