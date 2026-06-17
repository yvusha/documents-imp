S.No	
1	Create DNS name and create Certificate. from venafi
	extract the certs into Ca, cert, key use the passwd while we download the cert password
	
	openssl pkcs12 -in tin qa1.tms.gen2.corp.ad.ctc.pfx -nocerts -nodes -out tms-qa1-key.pem
	openssl rsa -in tms-qa1-aks-key.pem -out deccrypt.key
	
	openssl pkcs12 -in tms.gen2.corp.ad.ctc.pfx -clcerts -nokeys -out tms-qa1-aks-cert-pfx.pem
	openssl pkcs12 -in tms.gen2.corp.ad.ctc.pfx -cacerts -nokeys -chain -out tms-qa1-aks-ca-pfx.pem
	
	
	cat deccrypt.key | base64 -w 0 > key.log  
	cat tms-qa1-aks-ca-pfx.pem | base64 -w 0 > ca.cert.log 
	cat tms-qa1-aks-cert-pfx.pem | base64 -w 0 > cert.log
2	Create DNS maping ticket with firewall team with Arecord
3	
Commands used to convert the pfx to keyvault secrets
