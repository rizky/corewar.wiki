### Virtual Machine:
```
usage: ./corewar [options] [-n number] champion1.cor ...

OPTIONS
       -dump  nbr_cycles  : Dump the memory after nbr_cycles
       -dumpc nbr_cycles  : Colorized -dump
       -v N : Verbosity levels, can be added together to enable several
                - 2  : Show cycles
                - 4  : Show operations
                - 8  : Show deaths
                - 16 : Show PC movements (Except for jumps)
       -u : Decompile .cor back to .s
       -g : Printf  visualization
       -G : Ncurses visualization
  ```
  
![vm_usage_gif](http://g.recordit.co/ibcjoLsOtW.gif)

### In action:

#### Visualizer using printf:
![corewar in action_printf](https://github.com/rizkyario/42-corewar/blob/assets/corewar_in_action.gif)

#### Visualizer using ncurses:
![corewar_in_action_ncurses](https://github.com/rizkyario/42-corewar/blob/assets/corewar_in_action2.gif)