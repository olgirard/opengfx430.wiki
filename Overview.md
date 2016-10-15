# Introduction

The openGFX430 is a synthesizable Graphic controller written in Verilog and tailored for the [openMSP430](http://opencores.org/project,openmsp430) core.

![GFX Design Structure](http://opencores.org/usercontent,img,1473711243 "GFX Design Structure")
An example implementation based on the [DE0-Nano-SoC](http://www.terasic.com.tw/cgi-bin/page/archive.pl?Language=English&No=941) and [LT24 daughter board](http://www.terasic.com.tw/cgi-bin/page/archive.pl?Language=English&No=892) from Terasic can be found in the openMSP430 FPGA section ([see here](http://opencores.org/websvn,listing?repname=openmsp430&path=%2Fopenmsp430%2Ftrunk%2Ffpga%2Faltera_de0_nano_soc%2F#path_openmsp430_trunk_fpga_altera_de0_nano_soc_)).

# Features & TODOs

## Features

*   Support of the following graphic modes:

*   16bpp
*   8bpp
*   4bpp
*   2bpp
*   1bpp

*   Smart address generation unit for fast indirect memory access.
*   GPU allowing hardware FILL, COPY and COPY_TRANSPARENT operations.
*   Supports the [LT24](http://www.terasic.com.tw/cgi-bin/page/archive.pl?Language=English&CategoryNo=65&No=892) Terasic daughter card.

## TODOs

In no particular priority order:

*   RTL:

*   Add support popular video interfaces (i.e. probably SPI and VGA in addition to LT24).
*   Character processing unit.
*   Hardware cursor

*   Others:

*   Add proper block level verification environment.
*   Documentation.

# Download

### Design

The complete tar archive of the project can be downloaded [here](http://www.opencores.org/download,opengfx430) (OpenCores account required).

The following SVN command can be run from a console (or [GUI](http://www.syntevo.com/smartsvn/index.html)):

 `svn export http://opencores.org/ocsvn/opengfx430/opengfx430/trunk/ opengfx430` |

### ChangeLog

*   The [Core's ChangeLog](http://opencores.org/websvn,filedetails?repname=opengfx430&path=/opengfx430/trunk/ChangeLog_core.txt) lists the Video Controller updates.
*   Subscribe to the following [RSS](http://opencores.org/websvn,rss?repname=opengfx430&path=/opengfx430/&isdir=1) feed to keep yourself informed about ALL updates.
