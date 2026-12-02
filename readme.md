[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/StevenKitavi/VulnerableWebGoat.NET/badge)](https://scorecard.dev/viewer/?uri=github.com/StevenKitavi/VulnerableWebGoat.NET)

# WebGoat.NET version 0.3

## Build status

![build .NET 8](https://github.com/tobyash86/WebGoat.NET/workflows/build%20.NET%208/badge.svg)

## A Deliberately Vulnerable WebGoat Project with DevSecOps Controls Implemented 

## Security Gates 

+--------------------------------------------------------------------------------+
|                        CI/CD Pipeline Security Gates                           |
+----------------+----------------+----------------+----------------+------------+
|   Pre-Commit   |     Build      |      Test      |    Release     |   Deploy   |
+----------------+----------------+----------------+----------------+------------+
| - Secrets      | - SAST         | - DAST         | - Image        | - Admission|
|   scanning     | - SCA          | - IAST         |   signing      |   controllers|
| - Linting      | - Container    | - Pentest      | - SBOM         | - Runtime  |
| - Hooks        |   scanning     |   (staged)     |   generation   |   policies |
|                | - IaC scan     |                | - Artifact     | - Network  |
|                |                |                |   attestation  |   policies |
+----------------+----------------+----------------+----------------+------------+

## The DevSecOps Controls

```mermaid
flowchart LR
    %% Styling
    classDef success fill:#1a3a2a,stroke:#2ecc71,stroke-width:2px,color:#fff
    classDef parallel fill:#1e2a3a,stroke:#3498db,stroke-width:1px,color:#fff
    classDef group fill:#16213e,stroke:#0f3460,stroke-width:2px,color:#e0e0e0
    classDef kyverno fill:#2c1a3a,stroke:#9b59b6,stroke-width:2px,color:#fff
    classDef cosign fill:#1a2a3a,stroke:#f1c40f,stroke-width:2px,color:#fff
    classDef sast fill:#3a1a1a,stroke:#e74c3c,stroke-width:2px,color:#fff
    classDef sca fill:#1a3a3a,stroke:#1abc9c,stroke-width:2px,color:#fff
    classDef buildsec fill:#1a2a4a,stroke:#5dade2,stroke-width:2px,color:#fff
    classDef reposec fill:#2a1a3a,stroke:#e67e22,stroke-width:2px,color:#fff

    %% Trigger
    Trigger(["pipeline.yml<br/>on: push"]) --> Secret

    %% Stage 0 - Early gates + Repo Security
    Secret["0. Secret Scanning<br/>15s"]:::success

    Secret --> Ansible
    Secret --> PreBuildSec
    Secret --> RepoSecurity

    %% Parallel infrastructure path (top)
    Ansible["9. Ansible + CINC Audit<br/>23m 45s"]:::success
    Ansible --> DockerInstall["9. Docker Install + CI Setup<br/>7m 46s"]:::success
    DockerInstall --> DockerCIS["9. Docker CIS Hardening<br/>2m 40s"]:::success

    %% Repo Security Hygiene (independent / scheduled + PR)
    subgraph RepoSecurity["Repo Security Hygiene"]
        direction TB
        BranchProtect["0. Apply Branch Protection<br/>10s"]:::success
        Scorecard["OpenSSF Scorecard<br/>Repo Security Posture"]:::reposec
        DepReviewEarly["Dependency Review (PR)"]:::sca
    end

    class RepoSecurity group

    %% Pre-Build Security (SCA first, then SAST)
    subgraph PreBuildSec["Pre-Build Security Gates"]
        direction TB
        Grype["1b. Grype SCA<br/>2m 23s"]:::sca
        TrivyFS["1c. Trivy Filesystem SCA<br/>51s"]:::sca
        CodeQL["3. CodeQL Analyze (C#) - SAST<br/>2m 11s"]:::sast
    end

    PreBuildSec --> Build
    PreBuildSec --> BuildSecurity

    %% Main application path
    Build["1. Build<br/>39s"]:::success

    %% Parallel Build Security path
    subgraph BuildSecurity["Build Security (parallel)"]
        direction TB
        HardenRunner["StepSecurity Harden Runner<br/>• Least Privileged GITHUB_TOKEN<br/>• Pinned Dependencies<br/>• Credential exfiltration prevention<br/>• Source tampering detection<br/>• No-sudo job support"]:::buildsec
        Dependabot["Dependabot Version Updates"]:::success
        SecureDocker["Secure Dockerfiles<br/>(digest-pinned)"]:::success
        PreCommit["Pre-Commit Hooks<br/>Code Quality & Security"]:::success
    end

    class BuildSecurity group

    %% Artifact Signing after Build
    Build --> ArtifactSign["1a. Artifact Signing<br/>(JAR / binaries with Cosign)"]:::cosign
    BuildSecurity --> ArtifactSign

    ArtifactSign --> Test["2. Test<br/>42s"]:::success

    %% Binary Artifact Verification before Build & Push
    Test --> ArtifactVerify["3b. Application Binary<br/>Artifact Verification<br/>(Cosign)"]:::cosign

    ArtifactVerify --> BuildPush["4. Build & Push Image<br/>1m 3s"]:::success

    %% Post-image security
    BuildPush --> TrivyImg["5. Trivy Image Scan<br/>1m 26s"]:::success
    BuildPush --> Syft["5b. Syft → Generate SBOM<br/>39s"]:::success
    BuildPush --> Sign["6. Sign Image (keyless)<br/>18s"]:::success
    BuildPush --> SLSA["7. Generate SLSA Provenance<br/>20s"]:::success

    %% Convergence to Image Verification
    DockerCIS --> Verify
    TrivyImg --> Verify
    Syft --> Verify
    Sign --> Verify
    SLSA --> Verify

    Verify["8. Image Verification<br/>18s"]:::success

    %% Kyverno Deployment Gateway (right before Deploy)
    Verify --> Kyverno

    subgraph Kyverno["Kyverno Security Gateway<br/>(Deployment Admission Gate)"]
        direction TB
        K1["• Image signature & attestation verification (Cosign)"]
        K2["• Require resource requests/limits"]
        K3["• Disallow privileged / root containers"]
        K4["• Enforce Pod Security Standards (restricted)"]
        K5["• Block :latest tags & untrusted registries"]
        K6["• Require non-root + readOnlyRootFilesystem"]
        K7["• NetworkPolicy / Ingress restrictions"]
        K8["• Mandatory labels & securityContext"]
    end

    class Kyverno kyverno

    Kyverno --> Deploy["9. Deploy<br/>10s"]:::success

    %% Visual grouping
    class PreBuildSec group

```

## The next generation of the WebGoat example project to demonstrate OWASP TOP 10 vulnerabilities

This is a re-implementation of the original [WebGoat project for .NET](https://github.com/rappayne/WebGoat.NET).

This web application is a learning platform that attempts to teach about
common web security flaws. It contains generic security flaws that apply to
most web applications. It also contains lessons that specifically pertain to
the .NET framework. The exercises in this app are intended to teach about 
web security attacks and how developers can overcome them.

### WARNING!: 
THIS WEB APPLICATION CONTAINS NUMEROUS SECURITY VULNERABILITIES 
WHICH WILL RENDER YOUR COMPUTER VERY INSECURE WHILE RUNNING! IT IS HIGHLY
RECOMMENDED TO COMPLETELY DISCONNECT YOUR COMPUTER FROM ALL NETWORKS WHILE
RUNNING!

### Notes:
 - Google Chrome performs filtering for reflected XSS attacks. These attacks
   will not work unless chrome is run with the argument 
   `--disable-xss-auditor`.

## Requirements
- .NET 8 SDK

## How to build and run

### 1. Running in a Docker container

The provided Dockerfile is compatible with both Linux and Windows containers.  
To build a Docker image, execute the following command:

```sh
docker build --pull --rm -t webgoat.net .
```

Please note that Linux image is already built by pipeline and can be pulled from [here](https://github.com/users/tobyash86/packages?repo_name=WebGoat.NET).

#### Linux containers

To run the `webgoat.net` image, execute the following command:

```sh
docker run --rm -d -p 5000:80 --name webgoat.net webgoat.net
```

WebGoat.NET website should be accessible at http://localhost:5000.

#### Windows containers

To run `webgoat.net` image, execute the following command:

```sh
docker run --rm --name webgoat.net webgoat.net
```

Windows containers do not support binding to localhost. To access the website, you need to provide the IP address of your Docker container. To obtain the IP, execute the following command:

```sh
docker exec webgoat.net ipconfig
```
The output will include the IP of the 'webgoat.net' container, for example:

```
Ethernet adapter Ethernet:

   Connection-specific DNS Suffix  . : 
   Link-local IPv6 Address . . . . . : fe80::1967:6598:124:cfa3%4
   IPv4 Address. . . . . . . . . . . : 172.29.245.43
   Subnet Mask . . . . . . . . . . . : 255.255.240.0
   Default Gateway . . . . . . . . . : 172.29.240.1
```

In the above example, you can access the WebGoat.NETCore website at http://172.29.245.43.

#### Stopping Docker container

To stop the `webgoat.net` container, execute the following command:

```sh
docker stop webgoat.net
```

### 2. Run locally using dotnet.exe (Kestrel)

1. Build and publish WebGoat.NET with the following command:

```sh
dotnet publish -c release -o ./app 
```

The web application will be deployed to the `app` folder in the current directory.

2. Execute the web application on localhost with the following command:

```sh
dotnet ./app/WebGoat.NET.dll --urls=http://localhost:5000
```

The the WebGoat.NET website will be accessible at the URL specified with the `--urls` parameter: http://localhost:5000.

### 3. Run using a script
The WebGoat.NET projects ships with scripts that allow you to conveniently run the web application. The following scripts are located in the the "script" directory in the root of the project:
- runInDocker.bat - Runs the application in a Docker container on Windows.
- runInDocker.sh - Runs the application in a Docker container on Linux.
- runLocal.bat - Runs the application locally on Windows.
- runLocal.sh - Runs the application locally on Linux.

## Known issues:

1. The latest OWASP Top 10 is not covered. The uncovered vulnerabilities need to be added to the code base.
2. Educational documents/trainings for any categories of the latest OWASP Top 10 are not available.


# Verification after gpupdate /force (and preferably a reboot):
powershell
Get-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Services\LanmanWorkstation\Parameters" -Name RequireSecuritySignature
Get-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Services\LanmanServer\Parameters" -Name RequireSecuritySignature
# or
Get-SmbClientConfiguration | Select RequireSecuritySignature
Get-SmbServerConfiguration | Select RequireSecuritySignature
Both values should be 1 / True.
Legacy devices (very old printers, scanners, thin clients, etc.) that do not support SMB signing will break when signing is required. Test in a pilot OU first.
The two optional EnableSecuritySignature tasks can be removed if you only care about modern SMB2/SMB3.