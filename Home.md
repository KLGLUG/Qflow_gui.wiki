QFlow is a digital synthesis flow tool that is used to generate physical layouts of digital circuits from high definition codes like VHDL,Verilog.QFlow is a tool having a number of dependencies in it to perform tasks like logic synthesis ,placement,routing etc.All these processes are to be executed only via command line which is not very user friendly.To solve this issue , we have this project that gives the GUI of the QFlow Tool that is created using PyQt.

Qflow is a complete tool chain for synthesizing digital circuits starting from verilog source and ending in physical layout for a specific target fabrication process. In the world of commercial electronics, digital synthesis with a target application of a chip design is usually bundled into large EDA software systems like Cadence or Synopsys. As commercial electronics designers need to maintain cutting-edge performance, these commercial toolchains get more and more expensive, and have largely priced themselves out of all but the established integrated circuit manufacturers. This leaves an unfortunate gap where startup companies and small businesses cannot afford to do any sort of integrated circuit design. The algorithms for digital synthesis are all tied up in closed-source software, and development is controlled by a few EDA software vendors.
	From a long time ago, bits and pieces of open source software for digital synthesis have been developed. They perform the task of logic optimization and cell mapping admirably. The main drawback of these tools is that they lack sophistication in dealing with complicated structures in the verilog source code. The principal need for the synthesis tool is that it must be able to map a logic circuit to a standard cell library. For this reason, a number of open-source parsers like icarus and cver, which target either FPGAs or executable computer code, or both, have not been considered for qflow (however, they are both useful for functional verification of both the source code and the gate-level netlist; see the tutorial page for details on running icarus verilog for simulation).

Qflow has many dependencies 
Qrouter is one such dependency
Qrouter is a tool to produce vias and metallic courses to physically interface a netlist in a VLSI fabricating innovation. It is a maze switch, otherwise called an "over the cell" switch or an "sea of gate" switch. That is, not at all like a channel switch, it is typically bundled at the very least separating and places metal courses over the standard cells.Qrouter utilizes the standard open arrangements LEF and DEF as info and yield records. Take the cell meanings of a LEF record and investigate the geometry of every cell to decide contact focuses and course checks. Next, it peruses the area of the cell, the area of the pins and the rundown of associations from a DEF document, plays out the point by point way and composes a DEF record commented on as yield.

Yosys is another dependecy
Yosys  is  a  system  for Verilog  RTL blend.  It  at  present  has  broad Verilog-2005  help  and  gives  a fundamental  arrangement  of  combination  calculations  for  different  application  areas.  Chosen highlights and average applications
•     Process any synthesizable Verilog-2005 outline
•     Converting Verilog to BLIF/EDIF/BTOR/SMT-LIB/basic RTL Verilog/and so forth.
•     Built-in formal techniques for checking properties and proportionality
•     Mapping to ASIC standard cell libraries (in Liberty File Format)
•     Mapping to Xilinx 7-Series and Lattice iCE40 FPGAs
•     Foundation and additionally front-end for custom streams
Yosys can be adjusted to play out any combination work by consolidating the current passes (calculations) utilizing blend contents and including extra goes as required by expanding the Yosys C++ code base

IVerilog is a dependency of Qflow
Icarus Verilog is a free Verilog simulation and synthesis tool. It compiles source code
written in Verilog (IEEE-1364) into some target format. It also generates netlists for the
synthesis part. It's by far the best free tool and many people work on that making it more and
more complete day by day.

We use Qt for building GUI for Qflow
Qt is a cross-stage application system that is utilized to create application programming that can keep running on different programming and equipment stages with next to zero change to the hidden code base, while as yet being a local application with local abilities and speed .

PyQt is a Python connect from the Qt multiplatform GUI toolbox, executed as a Python module. PyQt is a free programming created by the British firm Riverbank Computing. It is accessible in wording like Qt forms before 4.5; this implies an assortment of licenses that incorporate the GNU General Public License (GPL) and business permit, yet not the GNU Reduced General Public License (LGPL). PyQt is perfect with Microsoft Windows, and also with a few
kinds of Unix, including Linux and macOS.
It can additionally has set of GUI feature