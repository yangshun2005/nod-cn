# PostgreSQL

Nod 在你的计算机上运行 PostgreSQL 17 来存储数据。二进制文件来自 [embedded-postgres-binaries](https://github.com/zonkyio/embedded-postgres-binaries)，以 Apache License 2.0 发布。macOS 和 Windows 构建重新打包了 EnterpriseDB 发布的 PostgreSQL 二进制文件。

## PostgreSQL 许可证

PostgreSQL 数据库管理系统（又称 Postgres，原名 Postgres95）

部分版权 (c) 1996-2025，PostgreSQL 全球开发组

部分版权 (c) 1994，加州大学董事会

特此授予出于任何目的使用、复制、修改和分发本软件及其文档的许可，无需付费，也无需书面协议，前提是上述版权声明、本段及以下两段出现在所有副本中。

在任何情况下，加州大学均不对任何一方承担因使用本软件及其文档而产生的直接、间接、特殊、偶然或后果性损害（包括利润损失）的责任，即使加州大学已被告知发生此类损害的可能性。

加州大学明确否认任何保证，包括但不限于对适销性和特定用途适用性的默示保证。据此提供的软件按"原样"提供，加州大学无义务提供维护、支持、更新、增强或修改。

## 捆绑的库

二进制文件包含保留各自许可证的共享库：ICU（Unicode 许可证）、OpenSSL（Apache License 2.0 或 OpenSSL 许可证）、libxml2（MIT）、zlib（zlib 许可证）、LZ4（BSD 2-Clause）、Zstandard（BSD）、XZ Utils（公有领域和 0BSD）、MIT Kerberos（MIT）、libedit（BSD）、OSSP uuid（MIT 风格），以及 GNU libiconv 和 gettext 运行时（LGPL 2.1 或更高版本，动态链接）。

LGPL 2.1 文本见 https://www.gnu.org/licenses/old-licenses/lgpl-2.1.html。你可以用自己构建的版本替换 `lib` 文件夹中的 libiconv 和 gettext 库。其源码见 https://ftp.gnu.org/gnu/libiconv/ 和 https://ftp.gnu.org/gnu/gettext/。如需获取 Nod 所附带版本的确切源码，请在 Nod 停止附带这些库后至少三年内，到 https://github.com/n8n-io/nod/issues 提交 Issue。