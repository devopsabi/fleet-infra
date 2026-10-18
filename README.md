# fleet-infra
Step 1: Create the Private Repository on GitHubCreate your target repository (e.g., fleet-infra) under your user account or organization as a Private repository.

Step 2: Generate a Fine-Grained PAT on GitHubGo to GitHub Settings > Developer settings > Personal access tokens > Fine-grained tokens.Click Generate new token.

Configure the token options:Token name: e.g., flux-cluster-authExpiration: Choose a reasonable duration (e.g., 90 days) 

Repository access: Select Only select repositories, then choose your specific private Flux repository.   

Set the required Repository permissions:Administration: Read-only (Needed if Flux needs to manage repository hooks/deploy keys, though optional depending on use case)

Contents: Read and write (Required so Flux can push cluster state changes back to Git)   Metadata: Read-only (Mandatory baseline for API access)

Click Generate token and copy it immediately.   
