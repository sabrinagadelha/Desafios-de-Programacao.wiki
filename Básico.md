# Iostream

A estrutura básica do código é semelhante à do C, mas a importação de bibliotecas é diferente:
```C++
#include<iostream>
using namespace std;
int main(){
    cout << "Hello World!";
    }
```
Com a biblioteca básica, ganhamos duas funções: cin e cout. Cin é usada para receber valores e cout para imprimir na saída.

# Vector

Essa bibliotecanos permite brincar com objetos do tipo vetor. A declaração de um vetor deve incluir o tipo de variável que ele guarda:
```C++
vector<int> vetor;
```
Observe que não precisamos indicar o tamanho do vetor e mesmo assim o programa não fica lentão. Essa biblioteca nos oferece diversas funções semelhantes ao python! 
### push_back (o primo do append)
Essa função adiciona um valor no final de um vetor
```C++
vector<int> vetor;
vetor.push_back(1);
vetor.push_back(2);
//vetor = (1, 2)
```
### size (o primo do len)
Essa aqui retorna a quantidade de elementos do vetor. Continuando no nosso exemplo anterior:
```C++
int tam;
tam = vetor.size()
//tam = 2
```
### swap
Troca os valores de dois vetores. 
