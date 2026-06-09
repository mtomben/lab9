# Independent Exploitation Challenge - Mission ORION

## 1. Selected Target & Version
- **Target Application:** Jenkins Automation Server
- **Version Identified:** 2.138 (Running on Jetty 9.4.z-SNAPSHOT)

## 2. Service Identification (Nmap Results)
El escaneo de puertos mediante Nmap reveló el puerto 8080 abierto ejecutando el servicio HTTP Jetty:
`8080/tcp open  http    Jetty 9.4.z-SNAPSHOT`

## 3. Vulnerability Research & CVE
- **Identified CVE:** CVE-2018-1000861
- **Description:** Existe un fallo de ejecución remota de código (RCE) en el framework web Stapler utilizado por Jenkins. Permite a usuarios no autenticados invocar métodos sobre objetos Java a través de URLs manipuladas, evadiendo el Groovy sandbox durante la fase de validación sintáctica.

## 4. Exploitation Methodology & Proof of Command Execution
Se utilizó una explotación manual mediante solicitudes HTTP GET estructuradas dirigidas al endpoint vulnerable:
`/securityRealm/user/admin/descriptorByName/org.jenkinsci.plugins.scriptsecurity.sandbox.groovy.SecureGroovyScript/checkScript`

Se inyectó un payload en Groovy para verificar la ejecución de comandos en el sistema operativo subyacente:
`"touch /tmp/maria_orion_challenge".execute()`

La ejecución exitosa se confirmó auditando el almacenamiento temporal del contenedor (`/tmp/`), constatando la existencia de los archivos creados de manera remota.

## 5. Reflection & Lessons Learned
- Comprender la mecánica manual (como el análisis de trazas de error de Java y las solicitudes HTTP crudas) es indispensable para diagnosticar entornos reales cuando las herramientas automáticas fallan.
- Las restricciones de entorno (como la ausencia de intérpretes o políticas estrictas de red perimetral en entornos de contenedores) pueden impedir el establecimiento de sesiones interactivas (Reverse Shells), obligando al analista a validar el impacto mediante la ejecución de comandos discretos y persistencia local.
