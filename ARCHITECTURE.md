```mermaid
    graph TD;
        A[User] --> B[Application];
        B --> C[API];
        B --> D[Database];
        C --> E[Authentication Service];
        D --> F[Music Service];
        D --> G[Metadata Service];
        F --> H[Playback Engine];
        G --> I[Recommendations Engine];
```