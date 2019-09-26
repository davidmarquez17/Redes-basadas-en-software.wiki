REDES VIRTUALES, REDES BASADAS EN SOFTWARE(SDN)

MARCO TEÓRICO

El avance y crecimiento de las organizaciones ha impulsado el desarrollo de nuevas tecnologías las cuales se han convertido de vital importancia para estas, ya sea por el ahorro que estas significan dentro de las mismas o las soluciones que les brindan. Una de estas tecnologías es la virtualización donde los recursos computacionales físicos se dividen en diferentes sistemas que simulan sus elementos y funcionalidades, facilitando la administración y gestión de la red.
Los primeros hipervisores o monitores de máquina virtual lograban que un equipo utilizando un sistema operativo fuera capaz de ejecutar uno o más clientes con los mismos o diferentes sistemas operativos, ahorrando así en costes. 

Con el aumento del uso de Internet en los hogares la demanda crecieron y los departamentos de IT tuvieron que ingeniarse como satisfacer las necesidades, ya que en empresas en crecimiento como Amazon donde el crecimiento era exponencial cada 6 o 9 meses, se doblaba la necesidad de recursos tecnológicos y la estrategia que se seguía era la de comprar mucho más de lo que se necesitaba y usar los recursos de otras empresas temporalmente, dando lugar a los primeros datacenter multiusuario, teniendo problemas en la administración de la comunicación entre equipos de la misma empresa.

Sin embargo, pese a la evolución de los servicios virtualizados, los equipos de red parecían quedar estancados y sus esfuerzos se dirigían a innovaciones relacionadas con el incremento de la velocidad y la mejora de los protocolos de transmisión de datos, quedando anclados en el uso de IP y MPLS como protocolos de comunicación.

SDN nace como consecuencia de la falta de la innovación y evolución de los proveedores de equipos de red, los cuales hacían tediosas las configuraciones y pruebas para la gestión de las mismas.(Gutiérrez Pozuelo, 2016).

***

SDN (Software defined net)


Las redes definidas por software (SDN) conocidas también como redes programables y automatizadas, se presentan como una propuesta que brinda mayor velocidad, infraestructura ágil y mejores costos en plataformas cloud IT, urge responder al dinamismo de las aplicaciones que requiere el usuario, estas redes al ser programables permiten funciones adicionales para los administradores, por ejemplo la posibilidad de administrar la red de forma dinámica, esto debido a que en las redes comunes es necesaria la configuración equipo por equipo para ingresar a switch o router, además es necesario recompilar (Ccoyllo, 2018).

Las redes definidas por software nos permiten facilitar diversos aspectos en el manejo de una red, por ejemplo un administrador de red puede darle forma al tráfico desde una consola de control centralizada sin tener que tocar conmutadores individuales.  El administrador puede cambiar cualquier regla de los conmutadores de red cuando sea necesario dando o quitando prioridad, o hasta bloqueando tipos específicos de paquetes con un nivel de control muy detallado.

ARQUITECTURA
Como ya se mencionó, este tipo de redes son aplicadas principalmente para la nube, en donde se tiene una arquitectura de múltiple arrendatario (multi-tenant architecture) de computación en nube porque permite al administrador manejar cargas de tráfico de manera flexible y más eficiente.  Esencialmente, esto permite al administrado usar menos conmutadores pequeños y costosos y tener más control que nunca sobre el flujo del tráfico de red (SearchDataCenter).

La arquitectura múltiple arrendatario es una arquitectura de software que consiste básicamente en crear una sola instancia de la aplicación que se ejecuta en el servidor, pero sirviendo a múltiples clientes u organizaciones. Está cada vez más extendido en el ámbito de la computación en la nube, hasta el punto de que algunos declaran que es el verdadero concepto de la nube (Villar, 2017).

PROTOCOLOS

OpenFlow.

Se define como un protocolo emergente y abierto de comunicaciones que permite a un servidor de software determinar el camino de reenvío de paquetes que debería seguir en una red de switches. Con el protocolo OpenFlow, una red puede ser gestionada como un todo, no como un número de dispositivos que gestionar individualmente, es el propio servidor el que dice a los switches dónde deben enviar los paquetes. Con esta tecnología, las decisiones que impliquen el movimiento de paquetes están centralizadas, por lo que la red puede ser programada independientemente de los switches.
OpenFlow facilita la interoperabilidad de los diferentes fabricantes, con sus equipos y las API, permitiendo controlar una red programada de forma independiente de los switch.

Operación OpenFlow en la Arquitectura SDN.

Componentes de un Switch OpenFlow

El switch está compuesto varias tablas de flujos con sus respectivos grupos de tablas asignadas, en las cuales un flujo de datos es comparado, para aplicar reglas de búsqueda y distribución de paquetes. El controlador gestiona al switch a través del protocolo OpenFlow, el cual permite añadir, actualizar y borrar los flujos de entrada, tanto de forma proactiva como reactiva.

Comunicación segura para un switch OpenFlow hacia el controlador.


El controlador se comunica con otros switches o un controlador SDN externo, a través de un canal OpenFlow, el cual es una abstracción que se asocia al hardware real del switch, para ser mapeado continuamente y que la red OpenFlow se comporte de forma coherente.


Los principales Controladores OpenFlow que hay disponibles hoy en día son:


El Controlador SDN OpenDayLight
El controlador de red SDN ODL, es una plataforma modular que utiliza servicios e interfaces comunes para construir y ejecutar aplicaciones, aprovechando las funcionalidades de otros paquetes, exportando servicios a través de interfaces Java. Muchos de estos servicios funcionan bajo el modelo proveedor-consumidor a través de una capa de adaptación llamada MD-SAL. Desde allí MD-SAL (la capa de abstracción del servicio) interactúa a nivel superior con el API REST, que conecta directamente el control con la capa de aplicación a través del API Northbound, y de igual forma comunica el control con la capa de Forwarding a través de MD-SAL, junto con el API Southbound y protocolos como OpenFlow.


Bloques Northbound y Southbound de ODL.

OpenDayLight utiliza a Maven POM.xml (Project Object Model), una herramienta de Java, para poder generar dependencias entre otros módulos y componentes externos. Maven está construido con una arquitectura basada en plugins que permite utilizar cualquier aplicación a través de una entrada estándar.

ONE Platform Kit (onePK) Se trata de un kit de desarrollo específico para tecnología (de Cisco) que incorpora una arquitectura propia de Cisco, como se muestra en la siguiente figura:


Cisco onePK Software Architecture.

Los elementos principales son los siguientes:
 Programas escritos en Java o C (otros lenguajes en el futuro). 
Una capa de presentación, o conjunto de APIs que enlazan las diferentes funciones y librerías de cada dispositivo y a través de cada sistema operativo de red.
 Un canal de comunicación entre la capa de presentación y una capa de infraestructura, que accede a los diferentes elementos de la red.
 La capa de infraestructura, que implementa el código específico de cada plataforma. 
Las implementaciones de las librerías Cisco onePK en las diferentes plataformas. Esta arquitectura no especifica separación física entre plano de control y plano de datos. De hecho, los diferentes SO de red pertenecen a los dispositivos de Cisco. En palabras de la propia Cisco, ofrece la aproximación más cercana a las redes programables , incluyendo los controladores SDN, APIs abiertas y redes virtuales a través de una gran variedad de modelos. A fin de aprovechar las funcionalidades de esta arquitectura y mostrar cómo onePK proporciona mejores prestaciones y mayor flexibilidad que otras implementaciones de SDN, Cisco ha desarrollado el Cisco Unified Access Data Plane (UADP). Se trata de un ASIC que soporta las APIs onePK, y que ha sido incorporado en switches de la compañía (concretamente el Catalyst 3850 Unified Access). Este ASIC proporciona acceso a métricas de bajo nivel de la red, así como una disminución del time-to-market de aplicaciones onePK. Como punto a favor de esta arquitectura, se puede mencionar que no es una arquitectura cerrada. Por ejemplo, nuevos protocolos, como OpenFlow, se pueden incorporar como agentes a onePK, permitiendo la transición a modelos estrictos de SDN.
VIRTUALIZACIÓN DE LAS FUNCIONES DE RED (NFV)

NFV (Network Function Virtualization) consiste en trasladar las funciones de red de dispositivos HW dedicados a servidores virtuales. Esto supone la consolidación de múltiples funciones en un solo servidor físico, desde esta red se da la sustitución de dispositivos de hardware dedicados y costosos tales como routers, firewalls y equilibradores de carga con dispositivos de red basados en software que se ejecutan como máquinas virtuales en servidores estándares de la industria.

NFV desacopla las funciones de la red de dispositivos de hardware dedicados y las traslada a servidores virtuales, y así se consolidan múltiples funciones en un único servidor físico. Este enfoque reduce los costos y minimiza la necesidad de envío de servicio técnico y el mantenimiento práctico, debido a que los dispositivos virtuales reemplazan dispositivos de red basados en hardware dedicados.

Los administradores de red manejan funciones de orquestación y administración a través de un sistema operativo que coordina los dispositivos virtuales que se ejecutan en una red. Al igual que las máquinas virtuales, los dispositivos virtuales pueden seleccionarse e implementarse en base a las necesidades de la red (Ciena).
Diferencias entre NFV y SDN
Una arquitectura NFV está compuesta por elementos de función de red virtualizada (VNFs, Virtualized Network Functions):

Dispositivos de función de red: switches, routers, puntos de acceso a red, equipo local de clientes (CPE, Customer Premise Equipment)…
Dispositivos TI relacionados con red: firewalls, sistemas IDS, sistemas de gestión de dispositivos de red…
Almacenamiento NAS: servidores de archivos o bases de datos conectados a la red.
 

La virtualización de estos dispositivos sigue el mismo principio que la aplicada a servidores y escritorios, es decir pasan a compartir recursos hardware genéricos. Ya no son recursos aislados con HW dedicado.

En la gestión de estos y la red de extremo a extremo, muchas implementaciones NFV utilizan controladores SDN (Software Defined Networking) como parte de su arquitectura. SDN se refiere a programas que controlan los equipos de redes para automatizar, siguiendo reglas establecidas, la entrega de servicios de forma ágil y óptima, balanceando uso y tráfico según necesidades (Orbit, 2018).

ARQUITECTURA SDN.
La arquitectura de las redes sdn se compone de dos planos principales lógicos y de datos   que abarcan 3 capas. 



Arquitectura básica SDN
Capa de aplicación (Application layer)
Es la de más alto nivel y desde donde se controla el comportamiento de la red, estas tienen que funcionar con respecto a las necesidades de los usuarios, requisitos del servicio y administradores. las aplicaciones de esta capa se deben comunicar con el controlador para que se transmitan las políticas a seguir en función de las necesidades de la organización, esta capa va más enfocada a la toma de decisiones
Capa de control (Control layer)
En esta se encuentra lo que se conoce como controlador SDN. Este, dispone de una vista abstracta de la red, y tiene como principal función la de cumplir con las políticas de red establecidas manualmente por un administrador o de manera dinámica por las aplicaciones SDN. Para ello, se comunica con los switches que tiene por debajo y añade entradas a sus tablas de flujo para indicarles cómo deben manejar los paquetes que lleguen.
Capa de infraestructura (Infrastructure layer)
Esta capa permite el flujo de información, en esta se encuentran los dispositivos de red encargados de re-enviar datos, en base a las configuraciones de la capa de control
API dirección norte (Northbound API).
Se utilizan para la comunicación entre el controlador y las aplicaciones SDN. Mediante esta interfaz, las diferentes aplicaciones comunican al controlador las políticas a implementar en la red de manera automatizada. También, se utiliza para que el controlador informe de posibles cambios en la arquitectura de red, y así solicitar nuevas instrucciones a ejecutar en función de cada situación.
API dirección sur.(Southbound  API)
Las SouthBound APIs facilitan al controlador la comunicación con los equipos de red. Mediante el uso de estas interfaces, el controlador puede realizar configuraciones dinámicas añadiendo, modificando o eliminando entradas en la tabla de flujo de cada dispositivo para satisfacer las demandas y necesidades en tiempo de ejecución.
EQUIPOS.

Para el despliegue de una arquitectura SDN, así como la comprensión del entorno, el objetivo es disponer de un entorno virtualizado que simule un escenario real, mediante el uso de máquinas virtuales independientes. se ha utilizado un único host para lanzar todas las máquinas virtuales. Pero dado que son independientes, podrían utilizarse de manera intercambiable y en diferentes equipos.

Por lo tanto, se necesitará de tres tipos de máquinas virtuales básicas:
1. Equipos (cliente/servidor): Máquina virtual que simulará las funciones de un PC convencional y que utilizaremos como cliente o servidor. Esta máquina es ajena a todo tipo de protocolo relacionado con SDN, y en caso de necesitar comunicarse con otro equipo lo hará utilizando los mecanismo habituales (IP, TCP, ARP, UDP…).
2. Switch: Máquina virtual que ejercerá las labores de un switch OpenFlow. Para ello, esta máquina hará uso del software de OpenVirtualSwitch. Dicho switch, operará como un simple dispositivo de reenvío (no dispondrá de plano de control) dentro de la red, siguiendo las órdenes establecidas en su tabla de flujos por el controlador.
3. Controlador: Máquina virtual cuya función será ejercer el papel de controlador SDN dentro de la arquitectura desplegada .
Para llevar a cabo el diseño, y a pesar de haber diferentes arquitecturas, se partió del objetivo de llegar a tener una estructura sencilla cuya máxima complejidad fuera la mostrada en la figura. 




MÁQUINA VIRTUAL TIPO 1: EQUIPO/HOST
Esta máquina virtual tendrá como sistema operativo LUbuntu como ya comentamos
previamente y dispondrá de 256 MB de RAM. Al ser una máquina que simplemente
hará las veces de cliente/servidor, se ha estimado oportuno que con dicha cantidad de memoria RAM será capaz de desempeñar sus funciones ampliamente. De esta manera, permitimos que al estar ejecutando todas las máquinas virtuales en paralelo una vez implementada la arquitectura, el host huésped no se sature. Respecto a las interfaces, dispone de 2 interfaces de red: una de tipo NAT para instalación y actualización de aplicaciones y una segunda en modo bridge que será la que utilizaremos para conectarnos a las otras máquinas virtuales (al ser esta de tipo host, únicamente se conectará a una máquina de tipo switch).


 MÁQUINA VIRTUAL TIPO 2: SWITCH OPENFLOW 

Esta máquina virtual utilizará también LUbuntu, pero dado que sus funciones serán algo más exigentes que las de un simple host, hemos decidido aumentar su capacidad de memoria RAM a 512 MB. Esta VM dispondrá de 5 interfaces para conectar el switch con los diferentes equipos y con el controlador. Sin embargo, no todas tienen por qué ser usadas en todos los escenarios necesariamente. Por defecto, Virtual Box dispone de hasta 8 tarjetas de red disponibles por máquina virtual, sin embargo, sólo 4 se pueden habilitar desde el entorno gráfico de usuario. Para saber cómo hacer uso de las 4 restantes diríjase al apartado 3.3.2 donde se muestra cómo añadir una quinta interfaz al switch. Adicionalmente, se dispone del software Open Virtual Switch instalado manualmente. Este permite simular un switch OpenFlow y su funcionamiento dentro de la máquina virtual. Para saber más acerca de OVS diríjase a la sección 2.2.1. Por último, para saber cómo crear, añadir o configurar un nuevo switch lea el punto “Configuraciones Previas” del guion de prácticas elaborado


 MÁQUINA VIRTUAL TIPO 3 : CONTROLADOR SDN 

Por último, tenemos la máquina virtual que ejercerá las funciones de controlador SDN. El controlador que utilizaremos en este entorno es OpenDaylight. En la sección 2.4.3 de este documento se dispone de un apartado más detallado sobre cómo elegir el controlador más adecuado para cada arquitectura SDN.

Teniendo en cuenta estos parámetros y las diferentes alternativas se llegó a la conclusión de que OpenDaylight era el controlador que mejor cumplía los requisitos de este proyecto. Ya que el principal objetivo era desplegar una infraestructura SDN lo más parecida posible a un escenario real, y dado que ODL era uno de los controladores más apoyados por grandes empresas (Cisco, Microsoft, Dell, Ericsson, Intel y un largo etcétera) y con una de las mayores comunidades de usuarios y desarrolladores frente a sus competidores, se concluyó que era una de las alternativas con más posibilidades de convertirse en estándar en un futuro, factor que declinó definitivamente la balanza.

El S.O. elegido como en todas las máquinas es LUbuntu, pero con una memoria RAM de 2758 MB debido al alto rendimiento exigido por las tareas de procesamiento del controlador.

 Se dispone de dos tarjetas virtuales de red: una de tipo NAT y otra en modo bridge para conectarla al switch Openflow. En caso de necesitar más en futuros escenarios (en los que hubiese más switches), estas pueden ser habilitadas. Dentro de las máquinas virtuales de tipo 3, utilizaremos dos versiones: una primera que incorpora una versión básica de OpenDaylight para pruebas a nivel de usuario y una segunda que dispondrá de una versión de ODL para desarrolladores de aplicaciones SDN. 


Beneficios de la SDN: las redes SDN son más flexibles y ahorran costes.

Cuando una empresa virtualiza su infraestructura de red, el personal IT puede adaptar la misma a las diferentes necesidades de la red sin necesidad de comprar nuevos nodos. Simplemente, bastará con reprogramar el software para hacer que la red se ajuste a los cambios.

Ya no será necesario adquirir nuevos componentes ni realizar una inversión en hardware para lograr que la red se adapte a la demanda. Se podrá hacer por software, reconfigurando el código en función de las necesidades.

Capacidad para administrar dinámicamente el ancho de banda según necesidades de cada recurso y tipo de usuario: Las redes están al servicio del negocio y no al revés.
Mayor agilidad en el despliegue y control de redes: Eso permite afrontar rápidamente cualquier cambio en el negocio y construir entornos de innovación de forma ágil.
Posibilidad de gestionar de forma centralizada todos los recursos de seguridad de la empresa: Desde firewalls a sistemas IPS/IDS que previenen intrusiones, soluciones de filtrado de URLs, sistemas sandboxing de identificación inteligente de amenazas y herramientas de análisis retrospectivas.
Monitorización continua de redes y usuarios (huella digital): Se visualiza su actividad desde un panel único para prever cualquier incidente y poder reaccionar a tiempo.
Generación de Analíticas: La gestión de las redes se acompaña de informes puntuales para conocer múltiples datos: qué/quién accede a qué, cuánto tiempo, desde dónde, con qué tipo de dispositivo, etc.





BIBLIOGRAFÍA

Gutiérrez Pozuelo, A. (2016, junio). Despliegue de una Infraestructura de Red Definida por Software. Recuperado de https://e-archivo.uc3m.es/bitstream/handle/10016/26886/TFG_Alberto_Gutierrez_Pozuelo_2016.pdf 

Ingrid Ccoyllo Sulca, M. G. Ing.. (2018). Redes definidas por Software (SDN). Recuperado de https://informatica.ucm.es/data/cont/media/www/pag-103596/transparencias/redes-por-software-SDN.pdf 

SearchDataCenter. (s.f.). Redes definidas por software (SDN). Recuperado de https://searchdatacenter.techtarget.com/es/definicion/Redes-definidas-por-software-SDN 

Villar, M. V. (2017). 19 mayo, 2017 Arquitectura multitenant ¿qué es y qué beneficios aporta? Recuperado de https://www.yunbitsoftware.com/blog/2017/05/19/arquitectura-multitenant-que-es/ 

universidad de la Rioja, Servicios de publicaciones. 2015.  Recuperado de https://biblioteca.unirioja.es/tfe_e/TFE001006.pdf.

Ciena. (s.f.). ¿Qué es NFV? Recuperado de https://www.ciena.com.mx/insights/what-is/What-is-Network-Functions-Virtualization_es_LA.html 

Orbit. (2018, 26 marzo). ¿QUÉ ES NFV, LA VIRTUALIZACIÓN DE FUNCIONES DE RED? Recuperado de https://www.orbit.es/nfv-la-virtualizacion-de-funciones-de-red/ 
	

