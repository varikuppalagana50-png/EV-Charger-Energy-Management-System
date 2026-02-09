#include <stdio.h>

int main(void)
{
    float voltage = 230.0;
    float current = 2.0;
    float power;

    power = voltage * current;

    printf("Power = %.2f W", power);
    return 0;
}
