# IoT security research artifact

The [v1.0.0 release](https://github.com/montyacuto/iot-artifact/releases/tag/v1.0.0)
links to the complete artifact package as one tarball hosted on
[Hugging Face](https://huggingface.co/datasets/montyacuto/iot-artifact/tree/v1.0.0).
The archive contains experiment code, recorded data, analyzed software, an
archive description, case runners, and a license and provenance index.

Download the
[tarball](https://huggingface.co/datasets/montyacuto/iot-artifact/resolve/v1.0.0/iot-artifact-final.tar.zst?download=true)
and [SHA-256 checksum](https://huggingface.co/datasets/montyacuto/iot-artifact/resolve/v1.0.0/iot-artifact-final.tar.zst.sha256?download=true)
into one directory, then run:

```sh
sha256sum -c iot-artifact-final.tar.zst.sha256
tar -I zstd -xf iot-artifact-final.tar.zst
cd iot-artifact-final
python3 verify_offline.py --full-hashes
```

See the archive's `README.md` for case-specific commands and `LICENSE.md` for
the terms and provenance of its components.

## Papers

- [Pulling the Seam: Investigating LLM Code Review of Combinatorially Malicious Contributions in Robotics Software Supply Chains](papers/pulling-the-seam.pdf), the paper that this artifact accompanies.
- [A Systematic Survey of Security Incidents and Threats in the Robotics Software Supply Chain](papers/robotics-supply-chain-survey.pdf), the companion survey.
