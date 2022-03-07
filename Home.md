`parr->pdata = malloc(50);` Se asigna la memoria para almacenar los elementos del arreglo

`char size[10];` Se asigna para definir la dimensión del arreglo

`char *endptr;` Variable para filtrar los elementos

`long Size2;` Conversión de caracteres a números a almacenar 

`char cont[10];` Donde se guardarán los elementos del arreglo

`if(fgets(size, 10, stdin) != NULL)` Input para guardar la dimensión del arreglo

`Size2 = strtol(size, &endptr, 10);` Conversión de char a long

`parr->size = Size2;` Asignación de memoria de la información ingresada

`for(int i = 0; i < Size2; i++ )` Ciclo para ingresar los elementos del arreglo dependiendo de la dimensión

`{fgets(cont, 10, stdin);` Input de los elementos

`*(parr->pdata+i) = strtol(cont, &endptr, 10);` conversión de char a long y luego se asigna la pos de memoria

`arrOut->pdata = malloc(50);` Posición de memoria para guardar los elementos de Arr1 en Arr2

`int pos = 0;` Dimensión inicial del arreglo

`int a = 0;` Condicional para usar dentro de un if

`for(int i = 0; i < arrIn1->size; i++)` Se leen los valores del Arr1 

`for(int j = 0; j < arrIn2->size; j++)` Se leen los valores del Arr2

`if(*(arrIn1->pdata+i) == *(arrIn2->pdata+j))` Se usa como condición de que si se encuentra un elemento coincidente entre los arreglos

`for(int k = 0; k < pos; k++)`  Ciclo de salida del elemento coincidente

`if(*(arrOut->pdata+k) == *(arrIn1->pdata+i))` Verificación de si ya el elemento se encontraba dentro del ArrOut

`a = 1;` En caso de ser cierto, a pasa a 1 y se salta a la siguiente instrucción

`if(a != 1)` Como a=1, se empieza la instrucción para guardar el elemento

`*(arrOut->pdata+pos) = *(arrIn1->pdata+i);` Se guarda el numero en el arreglo

`pos++;` Se aumenta la dimensión del arreglo 
 
`a = 0;` Se fija a en 0 para volver a recorrer el ciclo

`arrOut->size = pos;` Se asigna la cantidad de elementos a la dimensión del ArrOut que es el de salida. Intersección terminada