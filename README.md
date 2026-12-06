# 🔒 HardToModifyRuntimeConstants

[![License](https://img.shields.io/github/license/Hawkynt/HardToModifyRuntimeConstants)](https://github.com/Hawkynt/HardToModifyRuntimeConstants/blob/main/LICENSE)
[![Language](https://img.shields.io/github/languages/top/Hawkynt/HardToModifyRuntimeConstants?color=8957D5)](https://github.com/Hawkynt/HardToModifyRuntimeConstants)

[![CI](https://github.com/Hawkynt/HardToModifyRuntimeConstants/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Hawkynt/HardToModifyRuntimeConstants/actions/workflows/ci.yml)
![Last Commit](https://img.shields.io/github/last-commit/Hawkynt/HardToModifyRuntimeConstants?branch=main)
![Activity](https://img.shields.io/github/commit-activity/m/Hawkynt/HardToModifyRuntimeConstants)

[![Stars](https://img.shields.io/github/stars/Hawkynt/HardToModifyRuntimeConstants?color=FFD700)](https://github.com/Hawkynt/HardToModifyRuntimeConstants/stargazers)
[![Forks](https://img.shields.io/github/forks/Hawkynt/HardToModifyRuntimeConstants?color=008080)](https://github.com/Hawkynt/HardToModifyRuntimeConstants/network/members)
[![Issues](https://img.shields.io/github/issues/Hawkynt/HardToModifyRuntimeConstants)](https://github.com/Hawkynt/HardToModifyRuntimeConstants/issues)
![Code Size](https://img.shields.io/github/languages/code-size/Hawkynt/HardToModifyRuntimeConstants?color=4CAF50)
![Repo Size](https://img.shields.io/github/repo-size/Hawkynt/HardToModifyRuntimeConstants?color=FF9800)

[![Release](https://img.shields.io/github/v/release/Hawkynt/HardToModifyRuntimeConstants)](https://github.com/Hawkynt/HardToModifyRuntimeConstants/releases/latest)
[![Nightly](https://img.shields.io/github/v/release/Hawkynt/HardToModifyRuntimeConstants?include_prereleases&sort=date&filter=nightly-*&label=nightly&color=FF9800)](https://github.com/Hawkynt/HardToModifyRuntimeConstants/releases)
[![Downloads](https://img.shields.io/github/downloads/Hawkynt/HardToModifyRuntimeConstants/total)](https://github.com/Hawkynt/HardToModifyRuntimeConstants/releases)

> A C# proof-of-concept for storing constants that are extremely difficult to tamper with.

![HardToModifyRuntimeConstants](docs/hero.svg)

This code provides a technique for defining constants in C# code that are:
- 🛡️ Protected from runtime tampering via reflection
- ⚡ Efficiently accessible in runtime code
- 🔐 Obfuscated in the binary

This code is useful for scenarios where constant integrity is critical, such as:
- 🔒 Security-sensitive calculations
- 💰 Financial applications
- 🔑 Cryptographic functions
- 🧮 Scientific computing where precision matters
- 📋 Licensing mechanisms

## 🧭 Vision

A constant in a .NET assembly is trivially findable and trivially patchable: the value sits in the
metadata, a hex editor changes it, and nothing notices. This is a proof of concept for making that
expensive — constants that are obfuscated at build time and reconstructed at runtime, across four
escalating levels of difficulty, with the cost of each measured rather than asserted.

It is deliberately framed as *hard to modify*, not impossible. Anything running on the user's machine
can eventually be changed; the useful question is how much work it takes, and that question deserves
a benchmark instead of a claim.

## ✨ Features

- Four escalating protection levels, from simple encoding to runtime reconstruction
- A build-time obfuscator that runs as part of the normal build, so protected constants stay ordinary source
- BenchmarkDotNet measurements of what each level costs at runtime
- A security analysis that states what each level does and does not stop

## 📦 Installation

Clone the repository and build it — see [Building](#-building). This is a proof of concept, so there
is no package: the interesting part is the obfuscator and the demo, not a dependency to take.

## 🚀 Quick start

```csharp
// Simple usage example
double circleArea = Constants.Pi * radius * radius;
```

## ⚙️ How it works

The source employs multiple layers of protection across **four different security levels**:

### 🔒 Level 1: Basic Runtime Protection
- Simple bitwise inversion (`~value`)
- Triple-XOR obfuscated pointer
- Randomized keys that change each execution
- Pinned memory structures

### 🛡️ Level 2: Enhanced Runtime Obfuscation  
- Multi-layer bit rotation and byte scrambling
- Complex XOR chains with multiple keys
- Additional integer and mathematical constants
- **⚠️ VULNERABILITY**: Original values visible in executable

### 🔐 Level 3: Compile-Time Obfuscation
Instead of obfuscating at runtime, constants are obfuscated **during compilation**:

**🏗️ Build-Time Process:**
1. **ConstantObfuscator tool** runs before each build
2. Generates **cryptographically random keys** for this build session
3. Applies **complex multi-layer obfuscation**:
   - Identifier-based byte scrambling (8 different patterns per constant)
   - Variable bit rotation (1-31 bits based on identifier hash)
   - Multiple XOR layers with random keys and magic constants
4. Outputs `SecureConstants.generated.cs` with **only obfuscated hex values**
5. **No original values or obfuscation logic** visible in final executable

**🔐 Runtime Process:**
- Only **deobfuscation logic** exists in the binary
- Constants stored as seemingly random hex values (e.g., `0x01B73FC075550D0EUL`)
- Impossible to determine original values without knowing the build-specific keys

### 🛡️ Level 4: Asymmetric Encryption (One-Way Decryption)

1. **Prebuild tool** generates RSA-2048 key pair
2. **Public key encrypts** all constants at compile-time  
3. **Only private key stored** in executable (public key discarded)
4. **Runtime decryption** using stored private key
5. **Re-encryption prevention** - no public key available for attackers

### High-Precision Storage

- Double-precision versions are available for performance-critical code
- Decimals are also possible using the same technique

## 📈 Performance

Performance varies by security level:

### 🔒 Level 1: Basic (Fastest)
- Property access: Virtually no overhead
- Memory usage: Minimal - just pointer obfuscation
- JIT optimization: Full inlining possible

### 🛡️ Level 2: Enhanced Runtime  
- Property access: additional CPU cycles for deobfuscation
- Memory usage: Slight increase from additional transformations
- JIT optimization: Partial inlining due to complexity

### 🔐 Level 3: Compile-Time
- Same as Level 2
- **Build time**: +1-2 seconds for obfuscation generation

### 🛡️ Level 4: One-Way Decryption (Most secure)
- Property access: **RSA decryption overhead** (~10-50 milliseconds per access)
- Memory usage: Encrypted byte arrays + RSA keys (~1460 bytes total)
- JIT optimization: Limited due to RSA decryption complexity
- **Build time**: +2-3 seconds for RSA key generation and encryption

## 🧪 Test coverage

The project includes comprehensive tests covering **70+ test cases**:

**🧪 NUnit Tests**:
- ✅ **Pattern Validation**: 7 scrambling patterns × 10 random values = 70 test cases
- ✅ **Algorithm Correctness**: Round-trip validation of all obfuscation transformations
- ✅ **SecureConstants Accuracy**: Mathematical precision validation (π, e, √2, φ)
- ✅ **CryptoConstants Security**: Exception throwing behavior validation
- ✅ **Edge Case Handling**: Boundary conditions and error scenarios

**⚡ BenchmarkDotNet Performance Tests**:
- ✅ **Performance Profiling**: All 4 security levels benchmarked
- ✅ **Memory Analysis**: Allocation tracking and memory usage profiling  
- ✅ **Baseline Comparisons**: Relative performance cost measurement
- ✅ **JIT Optimization**: Inlining behavior analysis across levels
- ✅ **Statistical Analysis**: Multiple iterations with confidence intervals

## 🛡️ Security analysis

### 🔒 Level 1 & 2: Runtime Protection
**Against Runtime Tampering:**
To modify constants at runtime, an attacker would need to:
1. Find the obfuscated pointer field via reflection
2. Know the random key (which changes each execution)
3. Know the hardcoded pepper value
4. Calculate the actual pointer location
5. Modify memory using unsafe code

**⚠️ CRITICAL VULNERABILITY**: Original values and transformation logic visible in executable binary!

### 🛡️ Level 3 & 4: Compile-Time Obfuscation/Decryption

**Against Binary Analysis:**
An attacker analyzing the compiled executable sees:
```csharp
public readonly ulong Pi = 0x01B73FC075550D0EUL;  // Meaningless without keys
private static readonly long _storageKey = 0x2DE2A33664750458L;  // Changes every build
```
- ✅ **No original values** (3.14159...) anywhere in binary
- ✅ **Build-specific keys** - different for every compilation

- **Level 3:**
   - ✅ **No obfuscation algorithms** - only deobfuscation
   - ✅ **Complex multi-layer transformations** - nearly impossible to reverse without keys
- **Level 4:**
   - ✅ **RSA-2048 encryption** - cryptographically secure storage
   - ✅ **Runtime decryption capability** - constants are accessible when needed
   - ✅ **One-way operation** - values cannot be re-encrypted (no public key stored)
   - ✅ **Tamper evidence** - modified encrypted data will fail decryption
   
**Against Runtime Tampering:**
Even with reflection access, an attacker would need to:
1. Reverse-engineer the deobfuscation algorithm
2. Understand identifier-based scrambling patterns  
3. Know the build-specific random keys
4. Recalculate all transformations for desired values
5. Generate valid obfuscated replacements

**Against Binary Patching:**
Impossible without:
1. The original obfuscation tool and algorithms
2. Build-specific cryptographic keys
3. Understanding of identifier-based transformations
4. Recalculating scrambling patterns for each constant

**💡 Result**: Constants are effectively **immutable at the binary level**.

## 🏗️ Architecture

The implementation uses several advanced C# features across different security levels:

### 🔒 Level 1 & 2: Runtime Protection Features
**Read-Only Struct**: The underlying values are stored inside a read-only struct.

**Memory Pinning**: Constants are stored in a struct that's pinned in memory, preventing garbage collection and providing a stable address.

**Unsafe Code**: Pointer manipulation for direct memory access and obfuscation.

**Pointer Obfuscation**: The pointer to the struct is obfuscated using multiple XOR operations.

### 🔐 Level 3 & 4: Compile-Time Obfuscation/Encryption Features
**Build Integration**: MSBuild pre-build event automatically runs the obfuscator tool.

**Cryptographic Randomness**: Uses `RandomNumberGenerator.Create()` for secure key generation.

**Multi-Layer Obfuscation Algorithm**:
```csharp
// Example obfuscation process (simplified):
1. Identifier-based byte scrambling (8 patterns)
2. Bit rotation (1-31 bits based on hash)  
3. XOR with keyMix ^ 0xABCDEF0123456789UL
```

**Code Generation**: Dynamically generates `SecureConstants.generated.cs` with:
- Only obfuscated hex literals
- Build-specific random keys
- Corresponding deobfuscation methods

**Reverse Obfuscation**: Runtime deobfuscation applies transformations in reverse order:
1. XOR reversal
2. Bit rotation reversal (right rotation)
3. Byte unscrambling

**Clean API**: Despite the complex security measures, the API remains simple:
```csharp
double pi = SecureConstants.Pi;  // Seamless usage
```

## ⚠️ Limitations

- Slight performance overhead from deobfuscation (mitigated by JIT inlining)
- Slightly increased memory usage from storing both obfuscated and random values
- Not suitable for constants that need to be compile-time constants for the C# compiler
- Even while the JIT _tries_ to bake-in constants after first resolution it may still be possible to tamper the constant getting method to just return something else

## 🛠️ Building

### Prerequisites
- .NET 8.0 SDK or later
- C# compiler with unsafe code support enabled

### Building the Project
```bash
# Clone the repository
git clone <repository-url>
cd HardToModifyRuntimeConstants

# Build the obfuscator tool
dotnet build ConstantObfuscator/ConstantObfuscator.csproj

# Build the main project (automatically runs obfuscator)
dotnet build HardToModifyRuntimeConstants/HardToModifyRuntimeConstants.csproj

# Build the performance benchmarks (BenchmarkDotNet)
dotnet build PerformanceBenchmarks/PerformanceBenchmarks.csproj
```

### Running the Application
```bash
# Run the demo application (shows all 4 security levels)
dotnet run --project HardToModifyRuntimeConstants/HardToModifyRuntimeConstants.csproj

# Run performance benchmarks (BenchmarkDotNet)
dotnet run --project PerformanceBenchmarks/PerformanceBenchmarks.csproj --configuration Release
```

### Test Categories

**🧪 NUnit Test Suite** (`HardToModifyRuntimeConstants.Tests`):
- **Obfuscation Pattern Tests**: Validates scrambling/unscrambling algorithms (7 patterns × multiple test cases)
- **SecureConstants Tests**: Level 3 compile-time obfuscation correctness validation
- **CryptoConstants Tests**: Level 4 one-way decryption functionality validation
- **Random Value Testing**: Tests patterns with 10 random values per pattern

**⚡ BenchmarkDotNet Performance Suite** (`PerformanceBenchmarks`):
- **Constant Access Benchmarks**: Compares all 4 security levels
- **Integer Access Benchmarks**: Specialized benchmarks for integer constants
- **Decimal Access Benchmarks**: Tests high-precision decimal performance
- **Memory Diagnostics**: Tracks allocations and memory usage
- **Baseline Comparisons**: Shows relative performance costs

## ❤️ Support

If this project saves you time or money, consider supporting its development:

[![GitHub Sponsors](https://img.shields.io/badge/GitHub-Sponsor-EA4AAA?logo=githubsponsors)](https://github.com/sponsors/Hawkynt)
[![PayPal](https://img.shields.io/badge/PayPal-Donate-00457C?logo=paypal)](https://www.paypal.me/hawkynt)

## 📜 License

Licensed under LGPL-3.0-or-later — see [LICENSE](LICENSE).
