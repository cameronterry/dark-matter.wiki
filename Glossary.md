**Admin Domain**; in Dark Matter, this refers to the domain which powers all WordPress functionality located within /wp-admin/. It is on a separate domain and specifically, the one used to install and setup WordPress initially.

**AJAX**; abbreviation for asynchronous JavaScript and XML is a technique commonly used to make requests and to send/receive data a server in a web browser without reloading the entire page.

**Apache HTTPD**; colloquially referred to as "Apache", it is an open source HTTP server which can be used on Unix and Windows based operating systems. It is one of the more prevalent web server software in used for powering websites.

**Domain**; is an identification string which is commonly mapped to an IP address and is used to identify resources (servers) on the internet with a text-based label rather than abstract set of numbers which are hard to memorise.

**HTTP**; is a text-based protocol designed to send data structured in a certain way between two computers in a request-response mechanism.

**HTTPS**; is HTTP protocol wrapped in TLS/SSL to provide secure communication specifically for websites.

**Opinionated**; characterisation of assertiveness and dogmatism to borrow from the [Oxford Dictionary](https://en.oxforddictionaries.com/definition/opinionated). It is defining characteristic - rightly or wrongly - of Dark Matter domain mapping plugin and is the enabling factor in removal complicated options and part of the setup (in theory).

**Nginx**; pronounced "engine X", is an open source web server software used for powering websites. It was originally started with the explicit goal of outperforming Apache HTTPD.

**Primary Domain**; this refers to the domain in Dark Matter which has been chosen as the primary. In essence, this is the domain which is meant for the website to be known for and for which all other domains and URL variants should redirect to. It is best thought of as the "master" domain for a Site in WordPress.

**Root Site**; a term used in Dark Matter to refer to initial website created in a WordPress Network. WordPress Core at points refers to this as the "main site" but Dark Matter usually refers to it as the "root site". It is usually the website which is found at wp_posts without an Blog/Site ID in the table names.

**Single-Sign On/SSO**; this refers to the concept of a User logging into one website and then being simultaneously logged into other websites (based on access permissions). Dark Matter implements a version of this concept to show the Admin Bar on Primary Domain(s) with a login used on the Admin domain.

**Site**; refers to an individual Site within a WordPress Network. In technical terms, it is the number in the wp_[site]_ prefix. Certain aspects of WordPress Core still refer to a Site [as a "Blog" for now](https://developer.wordpress.org/reference/functions/get_current_blog_id/), but that [is changing](https://developer.wordpress.org/reference/classes/wp_site/). Please note; WordPress documentation and APIs for a time interchanged between terms "site" and "network".

**SSL/TLS**; are cryptographic protocols used to encrypt traffic across a computer network, whether internally or on the internet.

**Third-party cookies**; websites can (and often do) create cookies, usually in the form of user identification (post-login for example) and / or to remember user preferences. Third-party cookies refers to the practice of a website including code for a request to another website (on a different domain) and that other website storing cookies. Currently this is mechanism by which Dark Matter performs SSO; by including a request to the "Admin Domain" on websites served through the "Primary Domain".

**WordPress Network**; the more up-to-date name for WordPress multi-site. Dark Matter has been standardised to use this term instead as it more reflective of the naming used in the WordPress Admin and in [WordPress](https://developer.wordpress.org/reference/classes/wp_network/) [Core](https://developer.wordpress.org/reference/classes/wp_network_query/) itself.