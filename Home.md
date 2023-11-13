# Rasenmaeher UI docs

# Sequence diagrams for app behaviour
## 1. Enrollment flow 
- 1.1. Navigating to the app the first time
- 1.2. OTP login sequence
- 1.3. Enrollment sequence (if OTP was not admin otp)
- 1.4. Get mTLS key sequence
- 1.5. Start using the app with mTLS key

## 2. Use app with mTLS flow
- 2.2. Reconnect to the app at any time (with https://mtls.fqdn)
- 2.3. Reconnect to the app at any time (with https://fqdn)

## 3. User management flow
- 3.1. Create, activate, inactivate, delete invitecodes
- 3.2. Approve user enrollment
- 3.3. Promote and demote user
- 3.4. Revoke user

## 4. Get product data flow
- As of 1.0, TAK product directly integrated to RM UI
- 4.1. Get product items flow

# 1. Enrollment flow 
### 1.1. Navigating to the app the first time
```mermaid
sequenceDiagram
    actor User
    participant rm as rm.pvarki.fi
    participant ReactApp
    participant auth as Auth middleware
    participant Router
    participant login as /login/*
    participant app as /app/*
    participant RM

    User->>rm: Navigates to app
    rect rgb(20, 20, 20)
    note right of User: 1. New user sequence
    rm->>ReactApp: RM Nginx forwards to UI
    ReactApp->>ReactApp: User navigated to /whatever
    ReactApp->>auth: Check where they can go, init fetchUserType
    auth->>RM: GET /api/v1/check-auth/mtls_or_jwt
    RM->>auth: 403, no jwt or mtls
    auth->>Router: Give user /login please
    Router->>login: Get LoginView
    login->>ReactApp: Navigate user to /login
    ReactApp->>User: User redirects to /login
    ReactApp->>auth: Initiate fetchUserType
    auth->>RM: GET /api/v1/check-auth/mtls_or_jwt
    RM->>auth: 403, no jwt or mtls
    auth->>Router: Give user /login please
    Router->>login: Get LoginView
    login->>ReactApp: Navigate user to /login
    ReactApp->>User: User redirects to /login
    end
```
### 1.2. OTP login sequence
```mermaid
sequenceDiagram
    actor User
    participant rm as rm.pvarki.fi
    participant ReactApp
    participant auth as Auth middleware
    participant Router
    participant login as /login/*
    participant app as /app/*
    participant RM

   rect rgb(25, 25, 25)
    note right of User: 2. OTP login sequence
    User->>login: User supplies OTP to /login
    login->>RM: GET /api/v1/firstuser/check-code
    RM->>login: Return 200 for admincode
    login->>RM: POST /api/v1/token/code/exchange, OTP if it was admin one
    RM->>login: Give admin JWT
    login->>login: Save admin JWT to localStorage
    Note over Login: or
    login->>RM: GET /api/v1/enrollment/invitecode
    note over login: Check code for firstuser (admin) code, /invitecode for basic users
    RM->>login: Return 200 for invitecode
    login->>auth: Set OTPVerified true, save to userTypeContext
    auth->>Router: Give user /login/callsign
    Router->>auth: Is user OTPVerified or JWT or mTLS?
    auth->>Router: Response, User is OTPVerified
    Router->>login: Give CallsignSetupView
    login->>ReactApp: Redirect user to /login/callsign on success
    ReactApp->>auth: Initiate fetchUserType
    auth->>RM: GET /api/v1/check-auth/mtls_or_jwt
    RM->>auth: 403
    auth->>auth: But otpVerified is true, let them to /login/callsign
    auth->>Router: Give user /login/callsign
    Router->>login: Give CallsignSetupView
    login->>ReactApp: Redirect user to /login/callsign
    ReactApp->>User: /login/callsign
    User->>login: User gives their callsign "JANNE"
    login->>RM: POST /api/v1/firstuser/add-admin jwt, callsign 
    RM->>login: 200 and new admin JWT
    login->>login: Save new admin JWT to localStorage
    Note over login: or
    login->>RM: POST /api/v1/enrollment/invitecode/enroll callsign, invitecode
    RM->>auth: Return 200 and JWT for callsign "JANNE"
    auth->>auth: Save jwt, callsign, approvalCode to localStorage
    auth->>Router: Let user to /login/enrollment or /login/createmtls
    Note over Router: If OTPCode used was admin, let user to /login/createmtls
    Note over Router: This is based on response by /firstuser/check-code or /invitecode
    end
````

### 1.3. Enrollment sequence (if OTP was /enrollment/invitecode/enroll 200)
```mermaid
sequenceDiagram
    actor User
    participant rm as rm.pvarki.fi
    participant ReactApp
    participant auth as Auth middleware
    participant Router
    participant login as /login/*
    participant app as /app/*
    participant RM
rect rgb(35, 35, 35)
    note right of User: 3. Enrollment sequence
    User->>ReactApp: Navigates to /login/enrollment
    ReactApp->>auth: Initiate fetchUserType
    auth->>RM: GET /api/v1/check-auth/mtls_or_jwt
    RM->>auth: 200 has JWT
    auth->>RM: GET /api/v1/check-auth/validuser
    RM->>auth: 403 not valid user
    auth->>Router: Give user /login/enrollment
    Router->>login: Get EnrollmentView
    login->>login: Grab approvalCode from localStorage
    login->>login: Grab callsign from localStorage
    login->>ReactApp: Redirect user to /login/enrollment
    ReactApp->>User: /login/enrollment
    ReactApp->>ReactApp: User sees their approvalCode & approvallink as QR & copy
    Note over ReactApp: Awaits accepting by an Admin
    end
```

### 1.4. Get mTLS key sequence
```mermaid
sequenceDiagram
    actor User
    participant rm as rm.pvarki.fi
    participant ReactApp
    participant auth as Auth middleware
    participant Router
    participant login as /login/*
    participant app as /app/*
    participant RM
rect rgb(35, 35, 35)
    note right of User: 4. Createmtls sequence
    User->>ReactApp: Navigates to /login/callsign
    ReactApp->>auth: Initiate fetchUserType
    auth->>RM: GET /api/v1/check-auth/mtls_or_jwt
    RM->>auth: 200 has JWT
    auth->>RM: GET /api/v1/check-auth/validuser
    RM->>auth: 403 not valid user
    auth->>Router: Give user /login/createmtls
    Router->>login: Get CreateMtlsView
    login->>ReactApp: Redirect user to /login/createmtls
    ReactApp->>User: /login/createmtls
    User->>login: User attempts to DL their mTLS key
    login->>RM: GET /api/v1/enduserpfx
    RM->>login: Return mTLS key for Janne
    login->>User: Downloads the mTLS key for Janne
    User->>User: Install mTLS key for their device
    end

```

### 1.5. Start using the app with mTLS (admin)
```mermaid
sequenceDiagram
    actor User
    participant rm as rm.pvarki.fi
    participant ReactApp
    participant auth as Auth middleware
    participant Router
    participant login as /login/*
    participant app as /app/*
    participant RM
rect rgb(35, 35, 35)
    note right of User: 5. Using the app with mTLS (admin)
    User->>ReactApp: Presses "Login with mTLS" button in createmtls after installing the key in their device
    ReactApp->>auth: Initiate fetchUserType
    auth->>RM: GET /api/v1/check-auth/mtls_or_jwt
    RM->>auth: 200 has mTLS
    auth->>RM: GET /api/v1/check-auth/validuser
    RM->>auth: 200 is valid user
    auth->>RM: GET /api/v1/check-auth/validuser/admin
    RM->>auth: 200 is admin
    auth->>Router: Let user to /app/admin/* paths
    Router->>ReactApp: Redirect userf to /app/admin
    ReactApp->>User: /app/admin
    end
```
# 2. Use app with mTLS flow
### 2.1. Reconnecting to the app at any time (with https://mtls.fqdn)
```mermaid
sequenceDiagram
    actor User
    participant rm as rm.pvarki.fi
    participant ReactApp
    participant auth as Auth middleware
    participant Router
    participant login as /login/*
    participant app as /app/*
    participant RM
rect rgb(35, 35, 35)
    note right of User: 6. Reconnecting to the site any time
    User->>ReactApp: Navigates to a mtls.fqdn path
    ReactApp->>auth: Initiate fetchUserType
    auth->>RM: GET /api/v1/check-auth/mtls_or_jwt
    RM->>auth: 200 has mTLS
    auth->>RM: GET /api/v1/check-auth/validuser
    RM->>auth: 200 is valid user
    auth->>RM: GET /api/v1/check-auth/validuser/admin
    RM->>auth: 200 is admin
    auth->>Router: Let user to /app/admin/* paths
    Router->>ReactApp: Redirect user to /app/admin
    ReactApp->>User: /app/admin
    end
```

### 2.2. Reconnecting to the app by any time (with https://fqdn)
```mermaid
sequenceDiagram
    actor User
    participant rm as rm.pvarki.fi
    participant ReactApp
    participant auth as Auth middleware
    participant Router
    participant login as /login/*
    participant app as /app/*
    participant RM
 rect rgb(50, 50, 50)
    note right of User: 7. Approaching fqdn instead of fqdn. eg in case of closed the browser
      User->>rm: Navigates to app
    rm->>ReactApp: RM Nginx forwards to UI
    ReactApp->>auth: Initiate fetchUserType
    auth->>RM: GET /api/v1/check-auth/mtls_or_jwt
    RM->>auth: 403 has mTLS (as user browser does not supply it for https//fqdn)
    auth->>RM: GET /api/v1/check-auth/mtls_or_jwt
    RM->>auth: 403, no jwt or mtls
    auth->>Router: Give user /login please
    Router->>login: Navigate user to /login
    login->>ReactApp: Give user /login
    ReactApp->>User: User redirects to /login
    User->>ReactApp: Presses the "Login with keys" button
    ReactApp->>ReactApp: Link to https//mtls.fqdn
    ReactApp->>auth: Initiate fetchUserType
    auth->>RM: GET /api/v1/check-auth/mtls_or_jwt
    RM->>auth: 200 has mTLS
    auth->>RM: GET /api/v1/check-auth/validuser
    RM->>auth: 200 is valid user
    auth->>RM: GET /api/v1/check-auth/validuser/admin
    RM->>auth: 200 is admin
    auth->>Router: Let user to /app/admin/* paths
    Router->>ReactApp: Redirect user to /app/admin
    ReactApp->>User: /app/admin
    Note over ReactApp: All user<->server comms encrypted with mTLS
    end