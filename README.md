# Hydrowheel-power-generator

#include <stdio.h>

int main()
{
    float voltage, current, power;

    printf("HYDRO WHEEL POWER GENERATOR\n");

    printf("Enter Voltage (V): ");
    scanf("%f", &voltage);

    printf("Enter Current (A): ");
    scanf("%f", &current);

    power = voltage * current;

    printf("\n--- POWER GENERATION DETAILS ---\n");
    printf("Voltage = %.2f V\n", voltage);
    printf("Current = %.2f A\n", current);
    printf("Generated Power = %.2f Watts\n", power);

    return 0;
}
