##  Composition Formats in TableMaker
* Single Letter Code
```
p - Phosphate
P - Pentose
F - Fucose
H - Hexose
A - HexA
N - HexNAc
G - Neu5Gc
S - Neu5Ac
K - Kdn
Sl - NeuAcLac
s - Sulfate
```
* Byonic Encoding
```
HexNAc - HexNAc
Hex - Hex
Fuc - Fuc
dHex - dHex
NeuAc - Neu5Ac
NeuGc - Neu5Gc
Pent - Pen
GlcA - GlcA
IdoA - IdoA
DiNAcBac - Bac
Acetyl - Ac
Sulfo - S
Phospho - P
Na - Not supported
Sodium -  Not supported
```
Byonic Example: HexNAc(2)Hex(2)Fuc(1)

* ProteinProspector Encoding
```
      // proteinprospector to WURCS composition mapping
		prospectorMapping.put("Fuc", "Fuc");
		prospectorMapping.put("Galactosyl", "Gal");
		prospectorMapping.put("galactosyl", "Gal");
		prospectorMapping.put("HexNAc", "HexNAc");
		prospectorMapping.put("Glucosyl", "Glc");
		prospectorMapping.put("Phospho", "P");
		prospectorMapping.put("Sulfo", "S");
		prospectorMapping.put("NeuAc", "Neu5Ac");
		prospectorMapping.put("NeuGc", "Neu5Gc");
		prospectorMapping.put("Hex", "Hex");
		prospectorMapping.put("Xyl", "Xyl");
		prospectorMapping.put("Ac", "Ac");
```

* GlycoGenius Encoding
```
keys are glycogenius, values are WURCS equiavalents

        glycoGeniusMapping.put("p", "P");
		glycoGeniusMapping.put("s", "S");
		glycoGeniusMapping.put("H", "Hex");
		glycoGeniusMapping.put("HN", "HexN");
		glycoGeniusMapping.put("N", "HexNAc");
		glycoGeniusMapping.put("F", "Fuc");
		glycoGeniusMapping.put("S", "Neu5Ac");
		glycoGeniusMapping.put("G", "Neu5Gc");
		glycoGeniusMapping.put("X", "Xyl");
		glycoGeniusMapping.put("UA", "HexA");
```
## Composition Conversion

Repository for converting composition strings to WURCS: https://gitlab.com/glycoinfo/glycompconverter

List of monosaccharides and substituents are in the Readme file and the detailed lists are in this folder: https://gitlab.com/glycoinfo/glycompconverter/-/tree/master/src/main/resources/conf?ref_type=heads