

Redirect HTTP to HTTPS:PORT in Tomcat

Configuring Tomcat for using the keystore file – SSL config

# openssl pkcs12 -export -out ityug.com.pfx -inkey *.ityug.com.key -in *.ityug.com.crt


# keytool -importkeystore -srckeystore ityug.com.pfx -srcstoretype pkcs12 -destkeystore ityug.com.jks -deststoretype JKS

### keytool -importkeystore -srckeystore gvirtualclassroom.com.pfx -srcstoretype pkcs12 -destkeystore gvirtualclassroom.com.jks -deststoretype JKS

Open your Tomcat installation directory and open the conf folder. Inside this folder, you will find the server.xml file. Open it.

Add it to look like the following

Add the keystoreFile, keystorePass and changed the protocol declarations.

<Connector port="8443" protocol="HTTP/1.1" SSLEnabled="true"
maxThreads="150" scheme="https" secure="true"
keystoreFile="/home/vidyayug/ityug.com.jks" keystorePass="ityug123"
clientAuth="false" sslProtocol="TLS" sslVerifyClient="optional"
sslEnabledProtocols="TLSv1.2"/>

Let’s test it!
Start tomcat service and try to access https://localhost:8443. You will see Tomcat’s local home page.

Note if you try to access the default 8080 port it will be working too: http://localhost:8080


Configuring your app to work with SSL (access through https://localhost:8443/yourApp)

To force your web application to work with SSL, you simply need to add the following code to your web.xml file (before web-app tag ends):

<security-constraint>
<web-resource-collection>
<web-resource-name>securedapp</web-resource-name>
<url-pattern>/*</url-pattern>
</web-resource-collection>
<user-data-constraint>
<transport-guarantee>CONFIDENTIAL</transport-guarantee>
</user-data-constraint>
</security-constraint>

The url pattern is set to /* so any page/resource from your application is secure (it can be only accessed with https). The transport-guarantee tag is set to CONFIDENTIAL to make sure your app will work on SSL.

If you want to turn off the SSL, you don’t need to delete the code above from web.xml, simply change CONFIDENTIAL to NONE.

Make sure that your portal-ext.properties file in Liferay have this configuration lines:

web.server.protocol=https

Setup SSL on Nginx Tomcat

Need to use our current TLS certificates

openssl pkcs12 -export -out LE-wild.vigilante.io.pfx -inkey LE-wild.vigilante.io.key -in LE-wild.vigilante.io.crt

keytool -importkeystore -srckeystore LE-wild.vigilante.io.pfx -srcstoretype pkcs12 -destkeystore LE-wild.vigilante.io.jks -deststoretype JKS

Need to change in server.xml file

<Connector port="8443" protocol="org.apache.coyote.http11.Http11NioProtocol" maxThreads="150" SSLEnabled="true">
<SSLHostConfig protocols="TLSv1.1,TLSv1.2">
<Certificate certificateKeystoreFile="/etc/ssl/LE-wild.vigilante.io.jks" certificateKeystorePassword="ityug123"/>
</SSLHostConfig>
</Connector>

Nginx Configuration

server {

# listen 80;
listen 443 ssl;
server_name demo.ityug.com;

ssl on;
ssl_certificate $cerificate-path
ssl_certificate_key $keyfile-path

location / {
client_max_body_size 1024M;
proxy_pass https://IP_Addr:8443;
proxy_set_header X-Forwarded-Server $host;
proxy_set_header Host $host;
proxy_set_header X-Real-IP $remote_addr;
proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
proxy_set_header X-Forwarded-Proto $scheme;
proxy_set_header Upgrade $http_upgrade;
proxy_set_header Connection "upgrade";
proxy_read_timeout 1200s;

}
}


server {
server_name demo.ityug.com;
return 301 https://$host$request_uri;
}







Reference Links:

https://dzone.com/articles/setting-ssl-tomcat-5-minutes

http://tomcat.apache.org/tomcat-7.0-doc/ssl-howto.html

https://stackoverflow.com/questions/33208796/redirect-http-to-httpsport-in-tomcat

https://riptutorial.com/liferay/example/15084/how-to-enable-ssl-on-tomcat-and-liferay

https://stackoverflow.com/questions/1755170/setting-up-tomcat-ssl-failed-cannot-connect-to-ssl-channel

https://www.surekhatech.com/blog/use-secure-channel-https-after-login-in-liferay-portal

https://stackoverflow.com/questions/27354433/configuring-liferay-to-use-https

