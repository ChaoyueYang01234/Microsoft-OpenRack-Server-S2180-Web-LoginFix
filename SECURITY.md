# Security policy

This project concerns BMC firmware and management interfaces. Do not expose a BMC, serial bridge, browser debugging endpoint, or management credential to the public Internet. Report security issues privately to the repository maintainers.

The original AMI image used during this project has a documented factory/default web account of `admin` / `admin`. That pair may be mentioned in project documentation because it is part of the reproducibility record, but it must be treated as a public credential: use it only on an isolated lab network and change it immediately after first login. It is not a secret and must never be reused on an exposed system.

Do not publish live credentials, session tokens, raw account databases, browser cookies, private keys, or vendor firmware without separate authorization.
