This page will list as many helpful resources as I can compile for understanding Apache Guacamole and the other packages installed by this script.

- [Apache Guacamole Documentation](https://guacamole.apache.org/doc/gug/)
- [Apache Guacamole Releases](https://guacamole.apache.org/releases/)
- [Nginx Documentation](https://nginx.org/en/docs/)
- [Mozilla SSL Configuration Generator](https://mozilla.github.io/server-side-tls/ssl-config-generator/). Used to help create the Nginx configs.
- [Nginxconfig.io - Great site to generate configs](https://nginxconfig.io/) This is a bit more complex than the Mozilla tool, but also more powerful/complete.
- [Qualys SSL Labs - SSL Server Test](https://www.ssllabs.com/ssltest/). Useful for testing the security of your Nginx/SSL configuration.
- [Qualys SSL Labs - Server Rating Guide](https://github.com/ssllabs/research/wiki/SSL-Server-Rating-Guide). Helpful for understanding the scores provided by the test and how to accomplish higher scores overall.
- [Mozilla Observatory](https://observatory.mozilla.org) Similar to Qualys SSL Labs test. Less detailed but provides recommendations based on results to help improve implementation.
- [Content-Security-Policy.com](https://content-security-policy.com/) Information about CSP and its parameters.
- [Up and running with Apache Guacamole on CentOS 7](https://blog.ricosharp.com/posts/2019/Up-and-running-with-Apache-Guacamole-on-Centos7). Guide for setting up a Linux based AD DC. Useful as an LDAPS server for authentication into LDAP. Should be done on a server separate from Guacamole. Article is based on Ubuntu, I have tested with Debian 10.1.