Welcome to the helloword wiki!
one small mistake ruins one program！

#include<stdio.h>
#include<stdlib.h>
int sui()
{
	int a;
A:a=rand();
	if(a<=99&&a>=10)
		return a;
	else
		goto A;
}
int check(int a[],int size)
{
	int i,t;
	if(size==1)
		return 1;
	else
	{
		for(i=0;i<size-1;i++)
		{
			for(t=1;t<size-i;++t)//本来t=0,if语句一直return 0
			if(a[i]==a[i+t])
				return 0;
		}
	return 1;
	}
}
int main()
{
	int a[10],i;

	for(i=0;i<=9;)
	{
		a[i]=sui();
		if(check(a,i+1)==1)
			++i;
			else
				continue;
	}
	printf("数组为：\n");
	for(i=0;i<10;++i)
		printf("%d\t",a[i]);
return 0;
}