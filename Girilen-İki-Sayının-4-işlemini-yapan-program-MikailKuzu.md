#include<stdio.h>
#include<conio.h>
void main()
{
	int sayi1,sayi2;
	int toplam,carpma,fark;
	float bolme;
	printf("1.sayi: ");
	scanf("%d",&sayi1);
	printf("2.sayi:");
	scanf("%d",&sayi2);
	toplam = sayi1 + sayi2;
	carpma = sayi1 * sayi2;
	fark = sayi1 - sayi2;
	bolme = sayi1 / sayi2;
	printf("\ntoplam=%d\n",toplam);
	printf("carpma=%d\n",carpma);
	printf("fark=%d\n",fark);
	printf("bolme=%d\n",bolme);


	getch();
}