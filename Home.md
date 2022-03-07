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

`int a = 0;`

`for(int i = 0; i < arrIn1->size; i++)`

`for(int j = 0; j < arrIn2->size; j++)`

`if(*(arrIn1->pdata+i) == *(arrIn2->pdata+j))`

`for(int k = 0; k < pos; k++)`

`if(*(arrOut->pdata+k) == *(arrIn1->pdata+i))`

`a = 1;`

`if(a != 1)`

`*(arrOut->pdata+pos) = *(arrIn1->pdata+i);`

`pos++;`

`a = 0;`

`arrOut->size = pos;`