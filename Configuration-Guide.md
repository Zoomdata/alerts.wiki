This guide describes the server configuration components of the Alerts Service as of version 0.6.0.  In 0.6.0 the services use a combination of the Docker settings and Consul.  Consul provides service and configuration discovery shared with the Zoomdata application.

Configuration takes place in two locations.
1. The Docker configuration, defined in docker-compose.override.yml and shared.yml
2. Consul Discovery Service (typically deployed with Zoomdata)

On the first startup of the services all properties are loaded from the Docker configuration files.  Alerts Service comes with a docker-compose.yml file that defines the base services; users should not modify this file.  All user/system specific changes should be done in docker-compose.override.yml and shared.yml, as described in the installation instructions in the [[Administrator Guide]].

Properties in docker-compose.override.yml and some properties in shared.yml are static, meaning they are used at start up but not refreshed while the system is running. These static configuration items are (DOCKER_PROPERTY_NAME - DESCRIPTION):

1. The volume defined for PostGRESQL data in the docker-compose.override.yml file
1. SSL configuration for Alert Manager, defined in docker-compose.override.yml
1. POSTGRES_PASSWORD - The password for the postgres database
1. LOGGING_MODE - The logging mode (ie: INFO, DEBUG, ERROR, WARN) for all the containers
1. DISCOVERY_HOST - The IP for the Consul Server
1. DISCOVERY_PORT - The PORT for the Consul Server
6. SMTP_HOST - The mail dispatch SMTP hostname/IP.
7. SMTP_PORT - The mail dispatch SMTP port.

Changing static properties requires a restart of the services.

If a property is dynamic, meaning it can change through the lifecycle of Alert Service, then it can be specified in both shared.yml and the Consul Server. When each service starts for the first time it loads the configured properties from the environment defined by shared.yml and pushes them to Consul.  Subsequent requests for property values are made by the services to Consul.  Changing a property in shared.yml will have no effect if the property value already exists in Consul, properties are only read from the Docker environment when they do not exist in Consul.


These dynamic configuration items are (DOCKER_PROPERTY_NAME - CONSUL_PROPERTY_NAME - DESCRIPTION):

1. ZOOMDATA_URL - alerts.zoomdata.url - The Zoomdata url to reference for all querying related activities.
2. ZOOMDATA_USERNAME - alerts.zoomdata.username - The Zoomdata username.
3. ZOOMDATA_PASSWORD - alerts.zoomdata.password - The Zoomdata password.
4. ZOOMDATA_CLIENTID - alerts.zoomdata.clientid - The Zoomdata Oauth2 token clientid.
5. SHOW_URL - alerts.show.url - Whether or not to show the Zoodmata URL on the UI.
8. SMTP_FROM - alerts.smtp.from - The email you want the mail dispatch SMTP server to use.
9. SCREENSHOT_URL - alerts.screenshot.url - The URL for the screenshot service API endpoint.
10. SCREENSHOT_READ_TIMEOUT - alerts.read.timeout - (Optional) The read timeout for getting the screenshot.
11. SCREENSHOT_CONNECT_TIMEOUT - alerts.connect.timeout - (Optional) The connection timeout for getting the screenshot.

**Note** that if a password contains a dollar sign (‘$’) character it will need to be escaped in the YAML file using ‘$$’.  So if your password is pa$sword then enter as pa$$sword

The end result will look something like this in consul once properties are created or pushed up from the docker file:
![Consul Config Example](https://raw.githubusercontent.com/WerlingM/alerts_user_guide/master/images/consul_config_example.png)
