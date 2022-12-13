> #### Tabla de Contenidos

[Infraestructura](#infraestructura)

[Servidores de aplicación](#servidores-de-aplicación)

[Bases de datos](#bases-de-datos)

[Versión de Java](#versión-de-java)

## Infraestructura
* 1 Balanceador/Proxy
     > Servidor X86 8 cores 16Gb RAM

     > Linux RHEL 7.0

* 2 Nodos de APP 
     > Servidor X86 16 cores 32Gb RAM

     > Linux RHEL 7.0

* 2 Nodos de Base de datos 
     > Servidor X86 16 cores 32Gb RAM
     
     > Linux RHEL 7.0

## Servidores de aplicación
* Se instalara un servidor como balanceador o proxy que distribuira las cargas en dos aplciativos
* Se utilizara el producto de Oracle OTD 12c
* Se instalara como servidor de aplicaciones el producto de oracle Weblogic 12c
    
## Bases de datos
* Se instalara un RAC con dos nodos 
* Cada instancia utilizara el motor de BD Oracle 19c
    
## Versión de Java
* El aplicativo estara compilado en Java version 11
    
