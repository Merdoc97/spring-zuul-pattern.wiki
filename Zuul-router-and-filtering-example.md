spring zuul routing and filtering example 
![Activiti diagramm](http://i.piccy.info/i9/2d729b0fd19735a045024d5add16122b/1509229364/25720/1191598/zuul_router.jpg)
Current example shows how zuul can route without discovery.
Also current example shows how use zuul for filtering request between micro services and don't allow to achieve some controller if need some validation in distributed systems.
Current example little bit hard coded but shows functionality :)
How filter example works ? 
second system has endpoint /answer?value=
but router not allow access before checking conditions, and send check request to first system 
to endpoint /check?value
first system allow only if value equal first another variants not allowed.
Zuul checks if response status ok he route to system 2 or throw exception and not allow to achieve needful end point 