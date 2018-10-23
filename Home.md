#include <stdio.h>
#include <stdlib.h>
void tabuleiro(char CS2[3][3]) {//FUNÇÃO PARA MOSTRAR O TABULEIRO
	system("cls"); //COMANDO PARA LIMPAR A TELA
	printf("\t %c | %c | %c \n", CS2[0][0], CS2[0][1], CS2[0][2]);
	printf("\t-----------\n");
	printf("\t %c | %c | %c \n", CS2[1][0], CS2[1][1], CS2[1][2]);
	printf("\t-----------\n");
	printf("\t %c | %c | %c \n", CS2[2][0], CS2[2][1], CS2[2][2]);
}
int main() {
	char CS[3][3] = { '1','2','3',
					'4','5','6',
					'7','8','9' };  //VARIÁVEL PARA AS CASAS
	char resp;//VARIÁVEL DE RESPOSTA
	int cont_jogadas, l, c, vez = 0, i, j;
	do {
		cont_jogadas = 1;
		for (i = 0; i <= 2; i++) {//LOOP PARA LIMPAR A MATRIZ
			for (j = 0; j <= 2; j++) {
				CS[i][j] = ' ';
			}
		}
		do {
			tabuleiro(CS);
			if (vez % 2 == 0) {//IDENTIFICADOR DE VEZ CASO O JOGADOR FAÇA UMA JOGADA INVÁLIDA
				printf("JOGADOR X!\n");
			}
			else {
				printf("JOGADOR O!\n");
			}
			printf("Digite a linha:");
			scanf_s("%i", &l);
			printf("Digite a coluna:");
			scanf_s("%i", &c);
			if (l < 1 || c < 1 || l > 3 || c > 3) {//NUMEROS INVALIDOS PARA O JOGO
				l = 0;
				c = 0;
			}
			else if (CS[l - 1][c - 1] != ' ') { // ESPAÇO OCUPADO, JOGADA INVALIDA
				l = 0;
				c = 0;
			}
			else {
				if (vez % 2 == 0) {
					CS[l - 1][c - 1] = 'X';//COMANDO PARA JOGODOR 1
				}
				else {
					CS[l - 1][c - 1] = 'O';//COMANDO PARA JOGADOR 2
				}
				vez++;
				cont_jogadas++;
			}
			if (CS[0][0] == 'X' && CS[0][1] == 'X' && CS[0][2] == 'X') { cont_jogadas = 20; }//TODAS AS CONDIÇOES DE VITORIA PARA O JOGADOR X
			if (CS[1][0] == 'X' && CS[1][1] == 'X' && CS[1][2] == 'X') { cont_jogadas = 20; }
			if (CS[2][0] == 'X' && CS[2][1] == 'X' && CS[2][2] == 'X') { cont_jogadas = 20; }
			if (CS[0][0] == 'X' && CS[1][0] == 'X' && CS[2][0] == 'X') { cont_jogadas = 20; }
			if (CS[0][1] == 'X' && CS[1][1] == 'X' && CS[2][1] == 'X') { cont_jogadas = 20; }
			if (CS[0][2] == 'X' && CS[1][2] == 'X' && CS[2][2] == 'X') { cont_jogadas = 20; }
			if (CS[0][0] == 'X' && CS[1][1] == 'X' && CS[2][2] == 'X') { cont_jogadas = 20; }
			if (CS[0][2] == 'X' && CS[1][1] == 'X' && CS[2][0] == 'X') { cont_jogadas = 20; }

			if (CS[0][0] == 'O' && CS[0][1] == 'O' && CS[0][2] == 'O') { cont_jogadas = 30; }//TODAS AS CONDIÇOES DE VITORIA PARA O JOGADOR O
			if (CS[1][0] == 'O' && CS[1][1] == 'O' && CS[1][2] == 'O') { cont_jogadas = 30; }
			if (CS[2][0] == 'O' && CS[2][1] == 'O' && CS[2][2] == 'O') { cont_jogadas = 30; }
			if (CS[0][0] == 'O' && CS[1][0] == 'O' && CS[2][0] == 'O') { cont_jogadas = 30; }
			if (CS[0][1] == 'O' && CS[1][1] == 'O' && CS[2][1] == 'O') { cont_jogadas = 30; }
			if (CS[0][2] == 'O' && CS[1][2] == 'O' && CS[2][2] == 'O') { cont_jogadas = 30; }
			if (CS[0][0] == 'O' && CS[1][1] == 'O' && CS[2][2] == 'O') { cont_jogadas = 30; }
			if (CS[0][2] == 'O' && CS[1][1] == 'O' && CS[2][0] == 'O') { cont_jogadas = 30; }
		} while (cont_jogadas <= 9);//AQUI OCORRE A LIMITAÇÃO DO NÚMERO DE JOGADAS
		tabuleiro(CS);//CHAMANDO A FUNÇÃO PARA QUE O TABULEIRO FIQUE COMPLETO AO FIM DO JOGO
		if (cont_jogadas == 10) {
			printf("JOGO EMPATADO\n");
		}
		if (cont_jogadas == 20) {
			printf("JOGADOR X VENCEU!\n");
		}
		if (cont_jogadas == 30) {
			printf("JOGADOR O VENCEU!\n");
		}
		printf("Deseja iniciar um novo jogo? [S-N]\n");
		resp = getchar();
		scanf_s("%c", &resp);
	} while (resp == 's'|| resp == 'S');
	system("pause");
	return 0;
}