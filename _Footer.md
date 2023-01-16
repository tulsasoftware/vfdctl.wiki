# Important Resources
### Platform updates
Please make sure to bookmark the following pages, as they will provide you with important details on API outages, updates, and other news relevant to developers on the platform.
Check out our releases to find the latest binaries and a history of all released binaries.
Visit the Tulsa Software Repositories to find related open-source codebases.
In case of any document conflicts, assume the Vfdctl readme is most accurate.
### MQTT reference material
MQTT is extremely flexible and not as rigidly enforced as communications such as RPC or REST communications. This leaves lots of room for one-off implementations if systems are not intentionally designed. For our communications architecture, we have based our topic and payload structures off of the AWS best practices to ensure ultimate usability.
- Even if not using AWS IoT cloud communications, their [MQTT communication patterns](https://docs.aws.amazon.com/whitepapers/latest/designing-mqtt-topics-aws-iot-core/mqtt-communication-patterns.html) are widely applicable
- A good client GUI like [MQTTX](https://mqttx.app) or [MQTT Explorer](http://mqtt-explorer.com/) makes troubleshooting your system much easier but any app supporting MQTT 3.1.1 communications will suffice
- Using a [IoT Rules Engine](https://www.mphasis.com/content/dam/mphasis-com/global/en/home/case-study/application-service/ideas-in-action/Digital%20POV%20-%20Using%20Node-RED_Whitepaper.pdf) such as Node Red, AWS IoT Core, etc is essential to utilizing data with minimal coupling and maximal scalability
# Still have questions?
For the questions not covered here or to learn what we're currently working on, visit the [Tulsa Software slack channel](https://join.slack.com/t/tulsasoftware/shared_invite/zt-1gfuxtto0-OKwuAalzEK32Q_V_nONm5Q) to review topics, ask questions and learn from others.