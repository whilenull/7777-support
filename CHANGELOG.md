# Changelog

To update 7777, follow [the installation guide](README.md#installation-and-update).

## 1.3.0 (2026-12-17)

This is a free update for everyone who has a license. There is nothing to change in your AWS account.

New:

- Connect to another port of the database with [`--remote-port`](commands.md#--remote-port), for example for Babelfish ([#46](https://github.com/whilenull/7777-support/issues/46))
- Support AWS SSO ([#24](https://github.com/whilenull/7777-support/issues/24)) and `aws login` ([#72](https://github.com/whilenull/7777-support/issues/72)), without any other tool
- Show the `Name` tag of the databases in the list ([#29](https://github.com/whilenull/7777-support/issues/29)), and which Aurora instance is the writer or a reader ([#54](https://github.com/whilenull/7777-support/issues/54))
- With `--database`, the permission to list all the databases is no longer needed ([#71](https://github.com/whilenull/7777-support/issues/71))
- Support the AWS European Sovereign Cloud ([#74](https://github.com/whilenull/7777-support/issues/74))

Fixed:

- The container no longer keeps running, and costing money, when the connection fails or when you press Ctrl+C while it starts
- One failed connection of a database client no longer closes the whole tunnel ([#36](https://github.com/whilenull/7777-support/issues/36))
- When AWS or the network closes the tunnel, 7777 exits with an error instead of staying open without working
- Show a clear error when the local port is already in use ([#76](https://github.com/whilenull/7777-support/issues/76))
- Sessions that run from the same IP address no longer remove the IP rule of each other ([#75](https://github.com/whilenull/7777-support/issues/75))
- Connect to a database that was deleted and created again with the same name ([#64](https://github.com/whilenull/7777-support/issues/64))
- Find the public subnets of the default VPC, without `--subnet`
- `7777 uninstall` stops the running containers first, and waits longer for AWS to finish ([#66](https://github.com/whilenull/7777-support/issues/66))
- Show why the container could not start ([#37](https://github.com/whilenull/7777-support/issues/37)), and clearer errors for AWS credentials

Other changes:

- 7777 now uses the AWS SDK v3 and Node 22, and all its dependencies are up to date. The program is bigger: about 160 MB instead of 93 MB
- The license check also sends the version of 7777

## 1.2.1 (2026-06-09)

- Update the dependencies for security

## 1.2.0 (2026-01-29)

- Add the `--profile` option to choose the AWS profile ([#28](https://github.com/whilenull/7777-support/issues/28))

## 1.1.29 (2025-12-16)

- Fix the detection of your IP address ([#67](https://github.com/whilenull/7777-support/issues/67))

## 1.1.28 (2025-07-09)

- Improve the support of Aurora Limitless

## 1.1.27 (2025-07-07)

- Support ElastiCache Serverless ([#53](https://github.com/whilenull/7777-support/issues/53))

## 1.1.21 to 1.1.26 (2025-07-06)

- Add a version for Apple Silicon Macs ([#32](https://github.com/whilenull/7777-support/issues/32))
- Show the ARN of the container with `--verbose` ([#69](https://github.com/whilenull/7777-support/issues/69))

## 1.1.20 (2025-06-16)

- Show more details about the databases in the list

## 1.1.19 (2025-06-13)

- Support Aurora Limitless
