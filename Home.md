`    parr->pdata = malloc(50);`

    `char size[10];`
    `char *endptr;`
    `long Size2;`
    `char cont[10];`
    `if(fgets(size, 10, stdin) != NULL){`
        `Size2`
 `= strtol(size, &endptr, 10);`
        `parr->size = Size2`
`;`
        `for(int i = 0; i < Size2`
`; i++ ){`
            `fgets(cont, 10, stdin);`
            `*(parr->pdata+i) = strtol(cont, &endptr, 10);                     `
        `}`
    `}`
   
`}`
`void arrayCommon(struct array *arrIn1, struct array *arrIn2, struct array *arrOut)`
`{`
    `arrOut->pdata = malloc(50);`
    `int pos = 0;`
    `int a = 0;`
    `for(int i = 0; i < arrIn1->size; i++){       `
        `for(int j = 0; j < arrIn2->size; j++){`
            `if(*(arrIn1->pdata+i) == *(arrIn2->pdata+j)){`
                `for(int k = 0; k < pos; k++){`
                    `if(*(arrOut->pdata+k) == *(arrIn1->pdata+i)){`
                        `a = 1;`
                    `}`
                `}`
                `if(a != 1){`
                    `*(arrOut->pdata+pos) = *(arrIn1->pdata+i);`
                    `pos++;                 `
                `}`
                `a = 0;               `
            `}`
        `}`
    `}`
    `arrOut->size = pos;`
`}`