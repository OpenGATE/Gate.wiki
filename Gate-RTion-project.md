# Scope and objectives of the Project:
The OpenGATE collaboration is willing to help clinical users setting-up GATE into the clinics.
We are currently about 6 different ion therapy centers using, or about to use, GATE for clinical purposes.
For more information, have a look at the [new home page of the GateRTion project](http://www.opengatecollaboration.org/GateRTion) at the OpenGATE collaboration web site.
## The GATE-RTion project has 3 objectives:
1. Providing a stable and long term GATE release, called GATE-RTion, having all necessary features for dosimetric applications in Light Ion Beam Therapy facilities equipped with the Pencil Beam Scanning delivery technique. 
2. Providing a collection of tools necessary for the clinical users to interface GATE with the clinical environment
3. Developing guidelines for clinical users on how to implement GATE into the clinical routine using the provided tools

# Release plan and future developments:
### GATE-RTion release1.0 available! [GATE-RTion1.0!](https://github.com/OpenGATE/Gate/tree/GateRTion)
Configuration: GEANT4-10.3, ROOTv6.08.06, Physics-builder: QBBC_EMZ or QGSP_BIC_EMZ
### Release plan
* GATE-RTion V 1.0: all necessary features for dosimetric applications in Light Ion Beam Therapy facilities equipped with the Pencil Beam Scanning delivery technique for Protons + a set of Tools for the user
* GATE-RTion V2.0: Extension of V1.0 to carbon ion delivery
### Examples of potential future developments
New functionalities provided by the members of the OpenGATE collaboration will be available in the standard GATE release, however they will only be part of a new GATE-RTion release if clinical user interest is raised and common effort agreed with the uses to validate the features.
The developments listed below have been identified of potentially interest for the clinical users in future: 
* RBE modeling and implementation of the MKM model (Lydia Maigne)
* 4D simulations including 4D CT and 4D treatment delivery (David Boersma) 

# List of available Tools
The Open Resources for GATE Monte Carlo simulations (Open-ReGate) platform will be used to share and document all necessary Tools, including guidelines.
https://public.kitware.com/open-regate/index.php/Main_Page

# List of involved clinical facilities and partners
| LIBT facility/Partner |	City	| Country	| Representatives |
| ------------- | ------------- | ------------- | ------------- |
| MedAustron | Wiener Neustadt	| Austria	| Loïc Grevillot |
| The Christie NHS Foundation Trust | Manchster	| UK	| Adam Aitkenhead |
| UCLH | London | UK | Andrew Gosling |
| CPO	| Orsay	| France	| Ludovic De Marzi |
| CAL	| Nice	| France	| Marie Vidal	|
| Skandion	| Uppsala	| Sweden	| Erik Almhagen |
| LIBT facility/Partner |	City	| Country	| Representatives |

# List of involved clinical facilities and partners
| LIBT facility/Partner |	City	| Country	| Representatives |
| ------------- | ------------- | ------------- | ------------- |
| ACMIT | Wienner Neustadt | Austria | David Boersma |
| Medical University of Vienna | Vienna | Austria | Hermann Fuchs |
| CREATIS lab | Lyon | France | David Sarrut |
| LPC | Clermont-Ferrand | France | Lydia Maigne |
| PAN | Krakow | Poland | Antoni Rucinski |


# List of validation tests available
| Test Name | Type of test | Description | Status |
| ------------- | ------------- | ------------- | ------------- |
| TPSPencilBeam source | Functional testing (acceptance)	| Verifying that the spot positions at isocenter and number of particles delivered are as planned; and that the beam optics and energy properties are as set in the source file. | [Available](https://github.com/OpenGATE/GateContrib/tree/master/GATE-RTion)	|
| DoseActor | Functional testing (acceptance)	| Verifying that the energy/dose/dose-to-water are scored correctly for non-voxelized and voxelized geometries. | [Available](https://github.com/OpenGATE/GateContrib/tree/master/GATE-RTion) 	|



