#include <stdio.h>

int main(){
    char nome[50];
    int idade;
    int matricula;

    printf ("Digite seu nome: \n");
    scanf ("%s", nome);

    printf ("Digite sua idade: ");
    scanf ("%d", &idade);

    printf ("Digite sua matricula: ");
    scanf ("%d", &matricula);

    printf ("Olá, %s! Você tem %d anos e sua matrícula é %d\n", nome, idade, matricula);

    return 0;

}
