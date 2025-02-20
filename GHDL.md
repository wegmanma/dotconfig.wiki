```
'ghdl --clean
ghdl -a --std=08 /home/wegr/nanonis_gen6_hdl/02_Frontend/protocol/hss1_frontend_so.vhd
ghdl -a --std=08 /home/wegr/nanonis_gen6_hdl/02_Frontend/protocol/hss1_frontend_so_tb.vhd

ghdl -e --std=08 hss1_frontend_so_tb
ghdl -r hss1_frontend_so_tb --vcd=waveform.vcd

gtkwave waveform.vcd --save template.gtkw'

```
