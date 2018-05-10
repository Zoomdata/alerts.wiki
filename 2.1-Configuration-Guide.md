This guide describes the server configuration components of the Alerts Service as of version 0.6.0.  In 0.6.0 the services use a combination of the Docker settings and Consul.  Consul provides service and configuration discovery shared with the Zoomdata application.

Configuration takes place in two locations.
1. The Docker configuration, defined in docker-compose.override.yml and shared.yml
2. Consul Discovery Service (typically deployed with Zoomdata)

On the first startup of the services all properties are loaded from the Docker configuration files.  Alerts Service comes with a docker-compose.yml file that defines the base services; users should not modify this file.  All user/system specific changes should be done in docker-compose.override.yml and shared.yml, as described in the installation instructions in the [[Administrator Guide]].

Properties in docker-compose.override.yml and some properties in shared.yml are static, meaning they are used at start up but not refreshed while the system is running. These static configuration items are (DOCKER_PROPERTY_NAME - DESCRIPTION):

| Docker Property   | Description                                                                                        | Version | Required |
|-------------------|----------------------------------------------------------------------------------------------------|-------------------|-------------------|
| POSTGRES_PASSWORD | The password for the Postgres database                                                             | All | Yes |
| LOGGING_MODE      | The logging mode (ie: INFO, DEBUG, ERROR, WARN) for all the containers                             | All | No |
| DISCOVERY_HOST    | The IP for the consul server. This should not be 'localhost', but the IP address where consul is running, even if Docker is hosted on the same server as Zoomdata.  'localhost' points to the Docker container itself.                                                                     | All | No |
| DISCOVERY_PORT    | The port for the consul server.                                                                    | All | No |
| SMTP_HOST         | The mail dispatch SMTP hostname/IP.                                                                | 0.5 to 0.8.2 | Yes |
| SMTP_PORT         | The mail dispatch SMTP port.                                                                       | 0.5 to 0.8.2 | Yes |
| SMTP_AUTHNAME         | The mail dispatch SMTP username. Will set mail.smtp.auth to true, if not provided it will be set to false.                                                                       | 0.8.2 | No |
| SMTP_PASSWORD         | The mail dispatch SMTP password.                                                                       | 0.8.2 | No |
| SMTP_TLS         | true or false - Will set starttls enable/required to true or false.                                                                      | 0.8.2 | No |
| KEYSTORE_LOCATION | The Keystore JKS file's absolute file path within the alert-manager docker volume. | 0.7.0+ | No |
| KEYSTORE_PASSWORD | The Keystore JKS file's password.                                                  | 0.7.0+ | No |
| SERVER_PORT       | The SSL Server Port.  This is the _internal_ port for the docker container, usually 8443.  Needs to match the internal port reference in docker-compose.override.yml, e.g. - 8444:8443 (the second number is the internal port)                                                                | 0.7.0+ | No |
| ALLOW_UNSIGNED_CERT       | Defining whether you want to validate the Zoomdata Server's SSL Certificate or not. Useful for when you use an unsigned certificate on the Zoomdata server.                                                               | 0.7.0+ | No |

When defining the KEYSTORE_LOCATION remember that it is within the alert-manager docker volume. To push the JKS file within the volume you may need to define a `volumes` attribute in `docker-compose.override.yml` which is defined similar to: `./ssl_conf:/opt/zoomdata/conf`

Changing static properties requires a restart of the services.

If a property is dynamic, meaning it can change through the lifecycle of Alert Service, then it can be specified in both shared.yml and the Consul Server. When each service starts for the first time it loads the configured properties from the environment defined by shared.yml and pushes them to Consul.  Subsequent requests for property values are made by the services to Consul.  Changing a property in shared.yml will have no effect if the property value already exists in Consul, properties are only read from the Docker environment when they do not exist in Consul.

Something to note. If a property is not yet requested it will not post it to Consul. For instance, the SMTP_FROM property will only post to Consul from Docker once its used by the dispatch service.

These dynamic configuration items are:

| Docker Property            | Consul Property            | Description                                                        |
|----------------------------|----------------------------|--------------------------------------------------------------------|
| ZOOMDATA_URL               | alerts.zoomdata.url        | The Public Zoomdata URL to reference for all querying related activities. |
| ZOOMDATA_PRIVATE_URL               | alerts.zoomdata.private.url        |  (OPTIONAL - v0.7.1+) The private Zoomdata URL that is particularly useful for reverse proxies. If it is not defined then it will automatically be set to the public Zoomdata URL. |
| ZOOMDATA_USERNAME          | alerts.zoomdata.username   | The Zoomdata username.                                             |
| ZOOMDATA_PASSWORD          | alerts.zoomdata.password   | The Zoomdata password. This will be obfuscated upon use.           |
| ZOOMDATA_CLIENTID          | alerts.zoomdata.clientid   | The Zoomdata OAUTH2 Token ClientID.                                |
| SHOW_URL                   | alerts.show.url            | Whether or not to show the Zoomdata URL in the UI.                 |
| SMTP_FROM                  | alerts.smtp.from           | The email address you want the mail dispatch SMTP server to use.   |
| SCREENSHOT_URL             | alerts.screenshot.url      | The URL for the screenshot service API endpoint. See 
 screenshot service Note Below                  |
| SCREENSHOT_READ_TIMEOUT    | alerts.read.timeout        | (OPTIONAL) The read timeout for getting the screenshot.            |
| SCREENSHOT_CONNECT_TIMEOUT | alerts.connect.timeout     | (OPTIONAL) The connection timeout for getting the screenshot.      |
| ALERT_PRIORITIES                        | alerts.zoomdata.priorities | (OPTIONAL - v0.7.0+) The priorities that are displayed in an alert dropdown. If not defined, it will default to low,medium,high,critical |

**Note** that if a password contains a dollar sign (‘$’) character it will need to be escaped in the YAML file using ‘$$’.  So if your password is pa$sword then enter as pa$$sword

**Note** The screenshot service is packaged as part of the deployment.  For this configuration option use `http://screenshot_service:8080/service/screenshot`.  As Zoomdata updates the available screenshot options this URL may need to change to take advantage of new capabilities.

The end result will look something like this in consul once properties are created or pushed up from the docker file:
![Consul Config Example](https://raw.githubusercontent.com/WerlingM/alerts_user_guide/master/images/consul_config_example.png)

### REST Call to Update Consul Properties

As of the release of 0.8 there will be an access control panel where these dynamic properties can be updated. If you are locked out of the Alerts Service due to a URL or CLIENTID change you may need to update these by sending a POST request to: `/service/application-properties/setConfig`

For instance: 
`curl 'http://localhost:8081/service/application-properties/setConfig' -H 'Content-Type: application/json' -X POST -d '{"alerts.property.key":"alerts.property.value"}'`
