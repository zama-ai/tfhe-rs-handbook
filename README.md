<p align="center">
<!-- product name logo -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/zama-ai/tfhe-rs/assets/157474013/5283e0ba-da1e-43af-9f2a-c5221367a12b">
  <source media="(prefers-color-scheme: light)" srcset="https://github.com/zama-ai/tfhe-rs/assets/157474013/b94a8c96-7595-400b-9311-70765c706955">
  <img width=600 alt="Zama TFHE-rs">
</picture>
</p>

<hr/>

<p align="center">
  <a href="https://github.com/zama-ai/tfhe-rs-handbook"> 📃 Read Handbook</a> |<a href="https://docs.zama.ai/tfhe-rs"> 📒 Documentation</a> | <a href="https://zama.ai/community"> 💛 Community support</a> | <a href="https://github.com/zama-ai/awesome-zama"> 📚 FHE resources by Zama</a>
</p>


<p align="center">
  <a href="https://github.com/zama-ai/tfhe-rs/releases"><img src="https://img.shields.io/github/v/release/zama-ai/tfhe-rs?style=flat-square"></a>
  <a href="https://github.com/zama-ai/bounty-program"><img src="https://img.shields.io/badge/Contribute-Zama%20Bounty%20Program-%23ffd208?style=flat-square"></a>
</p>

## Abstract

This document presents TFHE-rs, Zama’s Rust library implementing an enhanced
variant of TFHE. TFHE is a well-known fully homomorphic encryption (FHE) scheme
that enables fast bootstrapping for small messages. TFHE-rs introduces advanced
encoding techniques to support larger message sizes and employs ciphertext
compression to mitigate expansion overhead. To provide a complete foundation, we
first recall the necessary cryptographic concepts required to understand TFHE.
We then present a comprehensive overview of TFHE-rs, detailing part of its core
algorithms and the methods used to construct homomorphic integer
ciphertexts—capable of encrypting, for example, a u64—thus significantly
expanding the range of possible message spaces. The document systematically
presents the operations available on these homomorphic integer types,
integrating references to the TFHE-rs API. Additionally, we offer extensive
benchmarking results that justify the design choices made in the library,
evaluating the latency of all integer operations introduced in this work.
Finally, we present recommended parameter sets that ensure secure and efficient
execution of these algorithms across a range of failure probabilities.


## Other resources


### TFHE-rs repository
The code is available [here](https://github.com/zama-ai/tfhe-rs).

### TFHE deep dive
- [TFHE Deep Dive - Part I - Ciphertext types](https://www.zama.ai/post/tfhe-deep-dive-part-1)
- [TFHE Deep Dive - Part II - Encodings and linear leveled operations](https://www.zama.ai/post/tfhe-deep-dive-part-2)
- [TFHE Deep Dive - Part III - Key switching and leveled multiplications](https://www.zama.ai/post/tfhe-deep-dive-part-3)
- [TFHE Deep Dive - Part IV - Programmable Bootstrapping](https://www.zama.ai/post/tfhe-deep-dive-part-4)
<br></br>

### Documentation
Full, comprehensive documentation is available here: [https://docs.zama.ai/tfhe-rs](https://docs.zama.ai/tfhe-rs).
<p align="right">
  <a href="#about" > ↑ Back to top </a>
</p>


## Support

<a target="_blank" href="https://community.zama.ai">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/zama-ai/tfhe-rs/assets/157474013/08656d0a-3f44-4126-b8b6-8c601dff5380">
  <source media="(prefers-color-scheme: light)" srcset="https://github.com/zama-ai/tfhe-rs/assets/157474013/1c9c9308-50ac-4aab-a4b9-469bb8c536a4">
  <img alt="Support">
</picture>
</a>

🌟 If you find this project helpful or interesting, please consider giving it a star on GitHub! Your support helps to grow the community and motivates further development.

<p align="right">
  <a href="#about" > ↑ Back to top </a>
</p>
