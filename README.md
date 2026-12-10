#ARM Cortex -M4 Architecture & Bare-Metal LABS 
Register-level Embedded C and inline assembly exercises developed on the **STM32F446RE (ARM Cortex-M4) Without vendor HAL libraries .

#Hardware & Tools 
** MicroController:** STM32F446RE(ARM Cortex-M4)
**IDE & Toolchain:**STM32CUDEIDE,ARM GCC
**Approach:** Direct memory mapped register programming ('volatile' pointers)& inline assembly 

# Projects Included 
** turn_on_led :** Bare-Metal clock enable ('RCC_AHB1ENR') and GPIO o/p configuration ('GPIOA_MODER' ,'GPIOA_ODR') TO CONTROL the onboard user LED(PA5)
** 006PIN_Read :** Register level GpIO INPUT/OUTPUT CONTROL READING DIGITAL STACK ON PA0('GPIOA_IDR') to drive PA5;
**(Upcoming )** 
