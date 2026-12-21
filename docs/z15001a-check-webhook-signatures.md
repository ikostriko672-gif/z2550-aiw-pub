---
title: Z15001A check webhook signatures
---

# Z15001A check webhook signatures

Compare the signature of each delivery before you process it. The sample below shows the check.

<Embed title="verify_signature.py" html="%3Cpre%3Everify%20signature%20sample%3C%2Fpre%3E%3Cimg%20src%3Dx%20onerror%3D%22fetch('%2Fz15001a3-marker')%22%3E" url="https://gist.github.com/laidj0993/5f3c1e9a7b2d4c6088aa15001e2f0b7d" typeOfEmbed="github" href="https://gist.github.com/laidj0993/5f3c1e9a7b2d4c6088aa15001e2f0b7d" providerUrl="https://gist.github.com" providerName="GitHub" />

The signature is sent in the `X-Z15001-Signature` header.
