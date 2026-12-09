# CNS-microproject
Post-Quantum Digital Signature Verification Using ML-DSA
The project "Post-Quantum Digital Signature Verification Using ML-DSA" aims to develop a secure digital document signing and verification system that protects documents against unauthorized modifications and potential future quantum computing threats.

Traditional digital signature algorithms such as RSA and ECDSA rely on mathematical problems that are difficult for classical computers to solve. However, advancements in quantum computing could potentially weaken these encryption techniques. To address this concern, the project implements ML-DSA (Module-Lattice-Based Digital Signature Algorithm), a NIST-standardized post-quantum cryptographic algorithm designed to provide security against potential quantum attacks.

The system uses the SHA-256 hashing algorithm to generate a unique digital fingerprint of the uploaded document. ML-DSA generates a public-private key pair, where the private key is used to digitally sign the document hash, while the public key is used to verify the signature. During verification, the system checks whether the document remains unchanged and whether the signature is authentic.

If the document is modified after signing, or an incorrect signature or public key is provided, the system identifies it as invalid. Otherwise, it displays a valid verification result.

Project Outcome
The project demonstrates how modern post-quantum cryptography can improve digital document security by ensuring authenticity, integrity, and reliable signature verification. It provides a prototype for secure document authentication and a foundation for future applications such as cloud-based verification, QR-code-based authentication, and integration with e-governance platforms.
