# Session & Cookie Flow — Diagrams

## 1 — Architecture overview

```mermaid
flowchart TD
    Browser --> ExpressServer
    subgraph ExpressServer[Express server]
        Session[express-session<br/>Handles cookie ID]
        UserMW[User middleware<br/>Fetches user model]
        Session --> UserMW
    end
    ExpressServer --> Routes[Route handlers]
    Routes --> Mongo
    subgraph Mongo[MongoDB Atlas]
        Sessions[(sessions collection)]
        Users[(users collection)]
    end
```

---

## 2 — Login flow (POST /login)

```mermaid
sequenceDiagram
    autonumber
    participant Browser
    participant ExpressSession as express-session
    participant AuthController as postLogin handler
    participant MongoUsers as MongoDB (users)
    participant MongoSessions as MongoDB (sessions)

    Browser->>ExpressSession: POST /login (email + password)
    ExpressSession->>ExpressSession: No cookie found, create empty session
    ExpressSession->>AuthController: next()
    AuthController->>MongoUsers: User.findById(...)
    MongoUsers-->>AuthController: Mongoose user document
    AuthController->>AuthController: Set session.user & isLoggedIn = true
    AuthController->>MongoSessions: session.save()
    MongoSessions-->>AuthController: saved
    AuthController-->>Browser: 302 redirect + Set-Cookie connect.sid=...
```

---

## 3 — Subsequent authenticated request

```mermaid
sequenceDiagram
    autonumber
    participant Browser
    participant ExpressSession as express-session
    participant MongoSessions as MongoDB (sessions)
    participant UserMW as User middleware
    participant MongoUsers as MongoDB (users)
    participant Controller

    Browser->>ExpressSession: GET /cart (Cookie connect.sid=...)
    ExpressSession->>ExpressSession: Verify HMAC signature
    ExpressSession->>MongoSessions: Look up session by ID
    MongoSessions-->>ExpressSession: session data
    ExpressSession->>ExpressSession: Hydrate req.session
    ExpressSession->>UserMW: next()
    UserMW->>MongoUsers: User.findById(session.user._id)
    MongoUsers-->>UserMW: full Mongoose document
    UserMW->>UserMW: req.user = Mongoose instance
    UserMW->>Controller: next()
```

---

## 4 — Middleware execution order

```mermaid
flowchart TD
    A[bodyParser.urlencoded<br/>Parses req.body] --> B[express.static<br/>Serves /public files]
    B --> C[express-session<br/>Reads cookie, sets req.session]
    C --> D[User middleware<br/>Sets req.user from MongoDB]
    D --> E[Route handlers<br/>/admin · / · /login · /logout]
```

---

## 5 — Cart and order operations

```mermaid
flowchart TD
    A[Cart update request<br/>addToCart or removeFromCart] --> B[user.save<br/>Persists cart to MongoDB users]
    C[POST /create-order] --> D[populate cart.items.productId]
    D --> E[New Order document<br/>Saved to MongoDB orders]
    E --> F[user.clearCart<br/>Empties cart, saves user]
```

---

## 6 — Full session lifecycle

```mermaid
stateDiagram-v2
    [*] --> Anonymous
    Anonymous --> LoggingIn: POST /login
    LoggingIn --> Authenticated: Session saved, Set-Cookie sent
    Authenticated --> Authenticated: Protected request (cookie -> session -> req.user)
    Authenticated --> Anonymous: POST /logout, session.destroy()
```
