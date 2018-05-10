To be written:
* Managing alerts via REST API

## Creating a Flexible Dispatch Service

This is a feature that was implemented in Alert Service 0.7.0. It provides the ability to have users create their own dispatch service to send Alerts in a way that is meaningful for their enterprise. Some examples of this include, but are not limited to, sending alert results via email, SMNP, or logged to a database of your choosing.

The flexible dispatch is a dockerized microservice that receives alerts by registering to a RabbitMQ queue. The microservice then registers with the Alert Service's consul service and can provide custom HTML that will be directly injected into the Alert configuration screen so that you may add properties such as JDBC URLs, recipients, or Logic conditions (ie: including a subject line in an email).

Using the default e-mail dispatch service provided in Alert Service, we have created a standalone docker container that you may pull to modify for your own business objectives.

You can find this standalone example in this repository under the folder (TBA).

The mail-alerting container contains a common folder which contains the necessary shared classes that are used by any dispatch service. Any dispatch service is a standard Springboot Web Application that extends the DispatchService class in order to be properly registered with Consul. We create the custom HTML form under `resources/dispatch.html` and this is the code that will be directly injected into our Alert Configuration form. To be successful, custom HTML must only contain the following tags `<span>` `<label>` `<input>` `<textarea>` `<select>` `<option>` `<style>`. Scripts are not yet supported, and the goal is to limit the amount of nested HTML and streamline the form.

When looking at MailService.java, it will receive a JSONObject if you invoke `JSONObject dispatchData = DispatchService.getDispatchData(alertResult);` This is JSON object is a key value store of the form values you created in the HTML code where key is the name attribute, and the value is the provided value for that associated form element.

For instance: `<input name="firstName" value="Alex"/>` will return a JSON object in the form `{"firstName":"Alex"}`

... More information to come once the Dispatch Example has been uploaded