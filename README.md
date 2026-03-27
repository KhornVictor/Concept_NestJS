Hello World 12345

``` 
src/
├── common/                    # <--- THE GLOBAL HUB
│   ├── decorators/            # Custom Decorators (e.g., @GetUserID)
│   ├── guards/                # Auth/Role Guards
│   ├── interceptors/          # Logging/Transform Interceptors
│   ├── middleware/            # Request logging/Compression
│   ├── pipes/                 # Custom Validation/Transformation
│   └── filters/               # Exception handling (HttpException)
│
├── auth/                      # <--- FEATURE SPECIFIC
│   ├── decorators/            # Decorators used ONLY in Auth
│   ├── dto/                   # Data Transfer Objects
│   ├── auth.controller.ts     # Implementation of Guards/Pipes
│   └── auth.service.ts
│
└── main.ts                    # Global binding happens here
```