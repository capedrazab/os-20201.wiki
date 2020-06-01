# Sistemas Operativos 
2020-1

[César Pedraza Bonilla](http://dis.unal.edu.co/~capedrazab/)


## Contenido

### Introducción
*  Revisión de Arquitectura de Computadores
*  Sistemas operativos. Introducción
*  Sistemas operativos. Objetivos, funciones, evolución
*  Estructura de los sistemas operativos
*  Servicios de los sistemas operativos
*  Llamadas de sistema.

Clase 16-03-2020 [video](https://drive.google.com/file/d/1kYLthVCb3koFZ8pM3liO3bRAcYoDadxY/view?usp=sharing) --
[pdf](https://github.com/capedrazab/os-20201/blob/master/SO_16032020.pdf)


### Procesos
*  Procesos. Descripción y control 
    * [fork-test](https://github.com/capedrazab/os-20201/blob/master/fork_test.c)

*  Comunicación de procesos
    * Archivos
    * Tuberías - procesos emparentados [src](https://github.com/capedrazab/os-20201/blob/master/pipes_parented.c)
    * Memoria Compartida 
        * Procesos emparentados [src](https://github.com/capedrazab/os-20201/blob/master/sharedMem.c)
        * Procesos no Emparentados RD [src](https://github.com/capedrazab/os-20201/blob/master/sharedMem_nonParented_reader.c)
        * Procesos no emparentados WR [src](https://github.com/capedrazab/os-20201/blob/master/sharedMem_nonParented_writer.c)
    * Paso de mensajes

*  Hilos - [pdf](https://github.com/capedrazab/os-20201/blob/master/hilos.pdf)
    [src](https://github.com/capedrazab/os-20201/blob/master/hilosTest.c)

*  Sincronización entre procesos. Transacciones atómicas
    * Taller de concurrencia - semáforos [pdf](https://github.com/capedrazab/os-20201/blob/master/taller-concurrencia.pdf)
    * Taller de mutex [pdf](https://github.com/capedrazab/os-20201/blob/master/guia_mutex.pdf)
    * Taller de mutex condicional - semáforos [pdf](https://github.com/capedrazab/os-20201/blob/master/guia_mutex_cond.pdf)

*  Scheduling
    * Scheduling [pdf](https://github.com/capedrazab/os-20201/blob/master/scheduling.pdf)



### Memoria
*  Asignación dinámica de memoria
*  Memoria principal
*  Memoria virtual. Memoria de usuario. Memoria de kernel
    * Memoria [pdf](https://github.com/capedrazab/os-20201/blob/master/tema3_memoria.pdf)



### Almacenamiento masivo
*  Servidor de sistema de archivos
*  Servicios del sistema operativo para almacenamiento
*  Sistema de archivos UNIX y WINDOWS

### Controladores
* Estructura del Kernel
* Módulos
* Controladores _block_ y _char_


## Bibliografía
 * Operating system concepts, Abraham Silberchatz. Editorial John Wiley. 2012.
 * Sistemas operativos diseño e implementación, Tanenbaum, Andrew S. Editorial Prentice Hall. 1995.
 * Operating Systems: Internals and design principle. William Stallings. Prentice Hall. 2012.
 * Linux Device Drivers [LDD](https://lwn.net/Kernel/LDD3/)
 
## Evaluación
* Primer parcial: 35%. (exposición: 10%   Taller práctico: 10%   Cuestionario: 15%) 
[pdf](https://github.com/capedrazab/os-20201/blob/master/parcial1.pdf)
* Segundo parcial
* Prácticas 30%

## Prácticas

* Práctica 1 - [pdf](https://github.com/capedrazab/os-20201/blob/master/practica1.pdf)
    * [nombres de mascotas](https://github.com/capedrazab/os-20201/blob/master/nombresMascotas.txt)

* Práctica 2 - [pdf](https://github.com/capedrazab/os-20201/blob/master/practica2.pdf) Entrega: 1 de Junio 2020


## Material adcicional

* Instrucciones para instalar kernel de c para jupyter [text](https://github.com/capedrazab/pc-20201/blob/master/jupyter_ckernel_docker_install) (previamente instalar jupyter)
* Notebook repaso C - pi [ipynb](https://github.com/capedrazab/os-20201/blob/master/c%20review.ipynb) 

* [Curso de comandos en Linux](https://www.codecademy.com/learn/learn-the-command-line)



***
## Clases

clase 18-03-2020 [video](https://drive.google.com/file/d/1qjGPQSVQZccAXTv4EEuGL1u_9OESZCdO/view?usp=sharing) -- [pdf](https://github.com/capedrazab/os-20201/blob/master/OS_18032020.pdf)

clase 25-03-2020 [video](https://drive.google.com/file/d/1UAZfU6kJSrznVdBTc6ZHg3SNz7K768o_/view?usp=sharing)-- [pdf](https://github.com/capedrazab/os-20201/blob/master/OS_25032020.pdf)

clase 30-03-2020 [video](https://github.com/capedrazab/pc-20201/blob/master/PC_31032020.pdf)

clase 25-03-2020 [video](https://drive.google.com/file/d/1UAZfU6kJSrznVdBTc6ZHg3SNz7K768o_/view?usp=sharing)-- 

clase 13-04-2020 pipes [video1](https://drive.google.com/file/d/1fp8UFp5EZ7wnt9P1XrS_AZSef4bQDMdK/view?usp=sharing)

clase 13-04-2020 pipes [video2](https://drive.google.com/open?id=1FdGTCFWpMWGbD853ZKgmSENLjEdPiSIk) - 

clase 20-04-2020 paso de mensajes [video](https://drive.google.com/file/d/1WGgRoQq_NBEY6p8FZ8PZLLnvCmfFBQNj/view?usp=sharing)

clase 22-04-2020 paso de mensajes [video](https://drive.google.com/file/d/12WYm-3z3hOBkLMRKApBYyYm8iaxRVJ_d/view?usp=sharing)
sockets client [src](https://github.com/capedrazab/os-20201/blob/master/cliente.c)
server [src](https://github.com/capedrazab/os-20201/blob/master/servidor.c)

clase 27-04-2020 Memoria compartida [video](https://drive.google.com/file/d/1SPxKRedFz4FfS0xQbhQlJ122dZBuIMXC/view?usp=sharing)

clase 29-04-2020 Memoria compartida [video](https://drive.google.com/file/d/1_0-3DrsFT6z3RJdeFJRo-w0iTA9wklVJ/view?usp=sharing)

Clase 04-05-2020 Exposiciones 1 [video](https://drive.google.com/file/d/1oDlr4CZ0tv94Ha7DYfPwPce-or3PauYF/view?usp=sharing)

Clase 06-05-2020 Exposiciones 2 [video](https://drive.google.com/file/d/1r1Rmc00Rldx9if_j9SeXw3V0jlNC5Mm2/view?usp=sharing)

Clase 13-05-2020 Semáforos [video](https://drive.google.com/file/d/1VMYB9oBGNkRP2pfVg_U3-AmH0R7IyXFY/view?usp=sharing)

Clase 18-05-2020 Scheduling [video](https://drive.google.com/file/d/1mu2kIGu6-pmJiSMVxTtOgGq1dviLC9kE/view?usp=sharing)

Clase 20-05-2020 Memoria parte 1 [video](https://drive.google.com/file/d/11DPZuaFXhp1KM6huVpiRBT9YcIt8mrH8/view?usp=sharing)

Clase 27-05-2020 Memoria parte 2 [video](https://drive.google.com/file/d/1F28kLUiu9Wmy6mbnfijQrIHN6BFzuAqq/view?usp=sharing)

Clase 01-06-2020 Memoria parte 3 [video](https://drive.google.com/file/d/1s66ppM8zVkXs_CE7OyAu-UPXZ7WKB0kl/view?usp=sharing)