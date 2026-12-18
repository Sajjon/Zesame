[![codecov](https://codecov.io/gh/Sajjon/Zesame/graph/badge.svg?token=g4LTYEkoLu)](https://codecov.io/gh/Sajjon/Zesame)

# Zesame

Zesame is an *unofficial* Swift SDK for Zilliqa.

It uses the Swift 6.1 toolchain in Swift 5 language mode. You can create and restore wallets, sign transactions and broadcast them to the network.

Zesame delegates signature operations to [K1](https://github.com/Sajjon/K1), which uses `libsecp256k1`. Zesame uses Zilliqa’s [JSON-RPC API](https://apidocs.zilliqa.com/#introduction).

## Getting started

The package targets iOS 16 and macOS 13 or later.

Swift Package Manager resolves the dependencies when you build the package or open it in Xcode.

Run the tests with compiler optimizations enabled to reduce execution time.

```sh
swift test -Xswiftc -O
```

## Transaction encoding
Zesame uses Protocol Buffers to package signed transactions. Requests to the Zilliqa JSON-RPC API use JSON.

[SwiftProtobuf](https://github.com/apple/swift-protobuf) provides the code generator and the Swift runtime.

### Install the code generator

The `protoc-gen-swift` plugin generates Swift source files from `.proto` definitions.

Follow the [Homebrew instructions](https://github.com/apple/swift-protobuf#alternatively-install-via-homebrew) to install the plugin.

```sh
brew install swift-protobuf
```

For example, to generate Swift code for a file named `my.proto`, run the following command.

```sh
protoc --swift_out=. my.proto
```

### SwiftProtobuf runtime

Swift Package Manager supplies the `SwiftProtobuf` module used by the generated code.

### Regenerate the transaction messages

From the repository root, run the following command.

```sh
protoc --swift_opt=Visibility=Public --swift_out=. Sources/Zesame/Models/Protobuf/messages.proto
```

The generated [messages.pb.swift](Sources/Zesame/Models/Protobuf/messages.pb.swift) sits alongside [messages.proto](Sources/Zesame/Models/Protobuf/messages.proto).

## Dependencies

[Package.swift](Package.swift) declares three external dependencies.

- [K1](https://github.com/Sajjon/K1) — secp256k1 key generation, ECDSA and Schnorr signatures (backed by libsecp256k1).
- [BigInt](https://github.com/attaswift/BigInt) — arbitrary-precision integer math for amounts and gas calculations.
- [swift-protobuf](https://github.com/apple/swift-protobuf) — encoding for signed transactions.

Zesame uses Apple’s `CryptoKit` and `CommonCrypto` for hashing, symmetric encryption and keystore key derivation.

## API

### Service interfaces

The `ZilliqaService` protocol exposes asynchronous methods. A Combine bridge is exposed via `ZilliqaServiceReactive` on types that conform to `CombineCompatible` (including `DefaultZilliqaService`), returning `AnyPublisher<_, Zesame.Error>`.

### Fetch a balance with async/await

The example assumes an existing `LegacyAddress` named `address`.

```swift
let service = DefaultZilliqaService(network: .mainnet)
do {
    let response = try await service.getBalance(for: address)
    print("Balance: \(response.balance)")
} catch {
    print("Failed to get balance, error: \(error)")
}
```

### Fetch a balance with Combine

Keep the subscription in a `Set<AnyCancellable>` named `cancellables`.

```swift
service.combine.getBalance(for: address)
    .sink(
        receiveCompletion: { if case .failure(let error) = $0 { print("Error: \(error)") } },
        receiveValue: { print("Balance: \($0.balance)") }
    )
    .store(in: &cancellables)
```

### Service methods

See [ZilliqaService.swift](https://github.com/Sajjon/Zesame/blob/main/Sources/Zesame/Services/ZilliqaService.swift) for the full surface. A snapshot of the async protocol:
```swift
public protocol ZilliqaService {
    var apiClient: APIClient { get }

    func getNetworkFromAPI() async throws -> NetworkResponse
    func getMinimumGasPrice(alsoUpdateLocallyCachedMinimum: Bool) async throws -> MinimumGasPriceResponse

    func verifyThat(encryptionPassword: String, canDecryptKeystore: Keystore) async throws -> Bool
    func createNewWallet(encryptionPassword: String, kdf: KDF) async throws -> Wallet
    func restoreWallet(from restoration: KeyRestoration) async throws -> Wallet
    func exportKeystore(privateKey: PrivateKey, encryptWalletBy password: String, kdf: KDF) async throws -> Keystore

    func getBalance(for address: LegacyAddress) async throws -> BalanceResponse
    func send(transaction: SignedTransaction) async throws -> TransactionResponse
}
```

# Explorer
While developing it might be useful for you to use the [Zilliqa explorer](http://viewblock.io/zilliqa/)

# License

**Zesame** is released under the [MIT License](LICENSE).
