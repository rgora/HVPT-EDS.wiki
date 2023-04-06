## Preparation of input files

Executing *xyz2eds.py* without any options returns the syntax:

```bash
Usage: xyz2eds.py [options] xyz file(s) or data dir(s)

Options:
  -h, --help       show this help
```

The following command should prepare a set of 2 input files, however, the script expects an input file template (in this case named *gamess.tmpl*).

```bash
> xyz2eds.py h2o-hoh.xyz h4o2.xyz
There's no gamess template. I'm punching one - please check
```

The template file looks as follows. One should edit it accordingly. Apart from standard GAMESS(US) keywords there's $EDS group in which the arrays of charges (MCH), multiplicities (MMUL) and the numbers of the last atoms in each monomer (MNR) are given. For instance, in the case of water dimer *mch(1)=0,0* indicates two neutral molecules, *mmul(1)=1,1* that their multiplicities are 1 (singlet) and *mnr(1)=3* indicates that the third atom is the last atom of the first monomer. The atoms of all monomers should be organized in blocks. Please note that for HVP-EDS calculations *runtyp* in *$contrl* group must be set to *eds*.

```bash
 $system mwords=10 memddi=100 parall=.t. $end
 $contrl scftyp=rhf runtyp=eds icharg=0 mult=1 units=angs
         maxit=100 nprint=7 exetyp=run mplevl=2 ispher=1
         icut=20 itol=30 aimpac=.f. cctyp=none $end
 $eds    mch(1)=0,0 mmul(1)=1,1 mnr(1)=3 $end
 $mp2    mp2prp=.t. code=ddi cutoff=1d-20 $end
 $ccinp  iconv=14 maxcc=100 $end
 $trans  cuttrf=1d-15 $end
 $scf    dirscf=.t. fdiff=.f. diis=.t. soscf=.f.
         conv=1d-11 swdiis=0.0001 npreo(1)=0,-1,1,9999 $end
 $basis  gbasis=ccd $end
@data
```

Once the template file is prepared one may generate the input files and run the calculations:

```bash
> xyz2eds.py h2o-hoh.xyz h4o2.xyz
> ls
h2o-hoh.inp  h4o2.inp
> Gamess h2o-hoh.inp  h4o2.inp
```

## Analysis of the results

After successful termination the essential data in the log files can be extracted using *geds.py* script (geds.py -h provides synopsis of all the options).

```bash
> geds.py -e kJ h2o-hoh.log h4o2.log
```

This will generate *energies.txt* file, containing a table with interaction energy components in kJ/mol units. A complete set of files used or produced in this tutorial is provided in the [examples](https://github.com/rgora/HVPT-EDS/tree/main/examples) folder.

```csv
# File: h2o-hoh.log Run Title: EDS

"#                        "; "            DE(HL)"; "          E(EL,10)"; "         E(EL,M,1)"; "         E(C-C,R1)"; "         E(C-D,R2)"; "         E(C-Q,R3)"; "         E(D-D,R3)"; "         E(C-O,R4)"; "         E(D-Q,R4)"; "         E(Q-Q,R5)"; "         E(EL,P,1)"; "          E(EX,HL)"; "        DE(DEL,HF)"; "            DE(HF)"; "           E(MP,2)"; "        E(EL,R,12)"; "         E(EL,M,2)"; "         E(C-C,R1)"; "         E(C-D,R2)"; "         E(C-Q,R3)"; "         E(D-D,R3)"; "         E(C-O,R4)"; "         E(D-Q,R4)"; "         E(Q-Q,R5)"; "         E(EL,P,2)"; "          E(DS,20)"; "      DE(EX-DEL,2)"; "           DE(MP2)"; 
"3                        ";              -10.754;              -30.832;              -26.205;               -3.257;              -10.311;               -1.497;               -8.164;                0.074;               -2.550;               -0.500;               -4.628;               20.079;               -6.040;              -16.793;               -0.631;               -0.037;                1.319;                0.149;                0.740;               -0.096;                0.822;               -0.114;               -0.098;               -0.084;               -1.356;               -4.637;                4.043;              -17.424; 

# File: h4o2.log Run Title: EDS

"#                        "; "            DE(HL)"; "          E(EL,10)"; "         E(EL,M,1)"; "         E(C-C,R1)"; "         E(C-D,R2)"; "         E(C-Q,R3)"; "         E(D-D,R3)"; "         E(C-O,R4)"; "         E(D-Q,R4)"; "         E(Q-Q,R5)"; "         E(EL,P,1)"; "          E(EX,HL)"; "        DE(DEL,HF)"; "            DE(HF)"; "           E(MP,2)"; "        E(EL,R,12)"; "         E(EL,M,2)"; "         E(C-C,R1)"; "         E(C-D,R2)"; "         E(C-Q,R3)"; "         E(D-D,R3)"; "         E(C-O,R4)"; "         E(D-Q,R4)"; "         E(Q-Q,R5)"; "         E(EL,P,2)"; "          E(DS,20)"; "      DE(EX-DEL,2)"; "           DE(MP2)"; 
"3                        ";              -10.754;              -30.832;              -26.205;               -3.257;              -10.311;               -1.497;               -8.164;                0.074;               -2.550;               -0.500;               -4.628;               20.079;               -6.040;              -16.793;               -0.631;               -0.037;                1.319;                0.149;                0.740;               -0.096;                0.822;               -0.114;               -0.098;               -0.084;               -1.356;               -4.637;                4.043;              -17.424; 

# Subsystem No: 3

"#                        "; "            DE(HL)"; "          E(EL,10)"; "         E(EL,M,1)"; "         E(C-C,R1)"; "         E(C-D,R2)"; "         E(C-Q,R3)"; "         E(D-D,R3)"; "         E(C-O,R4)"; "         E(D-Q,R4)"; "         E(Q-Q,R5)"; "         E(EL,P,1)"; "          E(EX,HL)"; "        DE(DEL,HF)"; "            DE(HF)"; "           E(MP,2)"; "        E(EL,R,12)"; "         E(EL,M,2)"; "         E(C-C,R1)"; "         E(C-D,R2)"; "         E(C-Q,R3)"; "         E(D-D,R3)"; "         E(C-O,R4)"; "         E(D-Q,R4)"; "         E(Q-Q,R5)"; "         E(EL,P,2)"; "          E(DS,20)"; "      DE(EX-DEL,2)"; "           DE(MP2)"; 
"h2o-hoh                  ";              -10.754;              -30.832;              -26.205;               -3.257;              -10.311;               -1.497;               -8.164;                0.074;               -2.550;               -0.500;               -4.628;               20.079;               -6.040;              -16.793;               -0.631;               -0.037;                1.319;                0.149;                0.740;               -0.096;                0.822;               -0.114;               -0.098;               -0.084;               -1.356;               -4.637;                4.043;              -17.424; 
"h4o2                     ";              -10.754;              -30.832;              -26.205;               -3.257;              -10.311;               -1.497;               -8.164;                0.074;               -2.550;               -0.500;               -4.628;               20.079;               -6.040;              -16.793;               -0.631;               -0.037;                1.319;                0.149;                0.740;               -0.096;                0.822;               -0.114;               -0.098;               -0.084;               -1.356;               -4.637;                4.043;              -17.424; 
```



