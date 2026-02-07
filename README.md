![Programação-Java_ Persistencia de datos y consultas con Spring Data JPA](https://github.com/genesysR-dev/2066-java-persitencia-de-datos-y-consultas-con-Spring-JPA/assets/91544872/e0e3a9f8-afc7-4e7b-be83-469351ef2d70)

# ScreenMatch

Creando tu primera API y conectándola al Front End

## 🔨 Objetivos del proyecto

1. Lograr que nuestra aplicación Screenmatch se logre conectar como página WEB.
   + Incluir una nueva dependencia de `spring-boot-started` pero ahora como `-web`
   + crear una nueva clase Application para realizar los cambios necesarios para usar nuestra nueva dependencia y que en lugar de interactuar con la consolo, lo podamos hacer mediante la página WEB.
   + En el proceso de ejecución, si intentamos correr el programa y nos lanza un error de uso del puerto 8080, podemos usar la siguiente configuración en `application.properties`: server.port=8081
2. Mostrar datos en página web vinculada. 
   + Comenzando con el uso de spring web, debemos crear una clase "Controller" que la que incluira los comandos para la vinculación de nuestro back con el front. Para que spring lo logré ubicar es muy importante el uso de las anotaciones `@RestController` y `@GetMapping("/series")@GetMapping("/series")`, con esto se irá ejecutando la lógica que establexcamos en nuestro código.
   + Para lograr realizar un test sencillo y comprobar el funcionamiento correcto de nuestra clase Controller, podemos crear un método sencillo que retorne una cadena de texto, algo como: `return "Primer mensaje de mi página"`
3. Cuidando la protección de datos para 
   + Ahora podemos empezar a traer la información que deseamos manejar en nuestra aplicación, para lo cual podemos crear un método que llame dicha información de nuestra BDD ysando la interface repositorio. Este nuevo método retornara una lista con la información solicitada. Por ahora solo se visualizará en el puerto 8080 la información en formato json.
   + Ahora bien, considerando que el proyecto se intenta ejecutar en el puerto 5500, debemos crear una clase "CorsConfiguration" en nuestro proyecto Java que configure los permisos para que lo que estamos haciendo se vea de igual manera en el puerto 5500. 


> Spring Framework ofrece una amplia gama de anotaciones para el desarrollo de aplicaciones web. Aquí están algunas de las anotaciones más comunes e importantes usadas en Spring para aplicaciones web:
> @Controller: Usada para marcar una clase como un controlador en el patrón MVC (Model-View-Controller). Esta anotación se utiliza para recibir peticiones y manejar lógica de negocios.
> 
> @RestController: Una variante de @Controller, específica para APIs RESTful. Combina las anotaciones @Controller y 
> @ResponseBody, señalando que cada método retorna un objeto serializado directamente en JSON o XML como respuesta.
> @RequestMapping: Define mapeos entre URLs y métodos de controlador. Especifica las URLs a las que un método del controlador debe responder y los métodos HTTP correspondientes (GET, POST, PUT, DELETE, etc.).
> @GetMapping, @PostMapping, @PutMapping, @DeleteMapping: Abreviaturas para las operaciones HTTP GET, POST, PUT y DELETE, respectivamente, en métodos de controlador.
> @RequestParam: Usada para mapear los parámetros de petición HTTP a los parámetros del método del controlador.
> @PathVariable: Usada para vincular variables de plantilla de URL a parámetros de métodos de controlador.
> @RequestBody: Utilizada para mapear el cuerpo de la petición HTTP a un objeto de entrada del método del controlador.
> @ResponseBody: Indica que el valor retornado por el método del controlador debe ser usado directamente como cuerpo de la respuesta HTTP.
> @Valid y @Validated: Utilizadas para activar la validación de entrada en el lado del servidor. Generalmente combinadas con anotaciones de validación, como @NotNull, @Size, @Min, @Max, entre otras.
> 
> @CrossOrigin: Utilizada para configurar permisos de acceso a recursos de diferentes orígenes (CORS - Cross-Origin Resource Sharing).
> 
> Estas son algunas de las anotaciones más usadas en el desarrollo de aplicaciones web con Spring. La aplicación de estas puede variar dependiendo de las necesidades específicas de tu aplicación y de las versiones de Spring usadas.