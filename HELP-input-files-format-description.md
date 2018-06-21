## D10 : Soil and Design data

The format of the D10 input files can be deduced from the FORTRAN code that reads the data :<br>
(https://github.com/jnsebgosselin/pyhelp/blob/master/pyhelp/HELP3O.FOR#L1342)

```FORTRAN
      READ (10, 5070) TITLE
 5070 FORMAT(A60)
      READ (10, 5080) IU10, IPRE, OSNO, AREA, FRUNOF, IRUN
 5080 FORMAT(I2,I2,2F10.0,F6.0,I2)
      IF (IRUN .EQ. 1) READ (10, 5090) CN2
      IF (IRUN .EQ. 2) READ (10, 5100) OCN2, SSLOPE, SLENG, CN2
      IF (IRUN .EQ. 3) READ (10, 5110) SSLOPE, SLENG, ITSOIL, IVEG, CN2
 5090 FORMAT(F7.0)
 5100 FORMAT(4F7.0)
 5110 FORMAT(2F7.0,2I3,F7.0)
C
      DO 1130 J = 1, 20
        READ (10, 5120, END = 1140) LAYER (J), THICK (J), ISOIL (J),
     1    PORO (J), FC (J), WP (J), SW (J), RC (J)
        LAY = LAY + 1
        READ (10, 5130, END = 1140) XLENG (J), SLOPE (J), RECIR (J),
     1    LAYR (J), SUBIN (J), PHOLE (J), DEFEC (J), IPQ (J), TRANS (J)
 1130 CONTINUE
 5120 FORMAT(I2,F7.0,I4,4F6.0,F16.0)
 5130 FORMAT(F7.0,2F6.0,I3,F13.0,2F7.0,I2,G14.6)
 1140 CONTINUE
```
`IRUN` : flag that tells HELP how to determine the curve number (CN) from the user inputs<br>
`IF (IRUN .EQ. 1)` : user input a value of CN2 directly<br>
`IF (IRUN .EQ. 2)` : used input a curve number and have the program adjust it for surface slope conditions<br>
`IF (IRUN .EQ. 3)` : the program compute a value based on the vegetative cover type, the default soil type and the surface slope condition.

`CNII` : curve number corresponding to antecedent condition II (AMC-II) in the SCS method and adjusted for slope.<br>
`OCN2` : AMC-II curve number for mild slope (unajusted for slope)<br>
`SSLOPE` : surface slope<br>
`SLENG` : slope length<br>
`ITSOIL` : default soil type<br>
`IVEG` : vegetation cover type


## D11 : Surface condition (Evapotranspiration)
The format of the D11 input files can be deduced from the FORTRAN code that reads the data :<br>
(https://github.com/jnsebgosselin/pyhelp/blob/master/pyhelp/HELP3O.FOR#L1299)
```FORTRAN
      READ (11, 5050) IU11, CITY11
      READ (11, 5060) ULAT, IPL, IHV, ULAI, EDEPTH, WIND, HUM1, HUM2,
     1  HUM3, HUM4
 5040 FORMAT (I2/I2/A40/12F6.2)
 5050 FORMAT (I2/A40)
 5060 FORMAT (F10.2,I4,I4,F7.0,F8.0,5F5.0)
```

