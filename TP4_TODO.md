# TO DO, Development
- Consolidate the TP4_RAW_VCU128 and TP4_multipair_VCU128 firmware designs into a single design to be compiled with a variable number of pairs, for either TP4_COMPACT or Single_ETU hardware designs
- Continue work on TP4_1CHIP_ZCU102
- Resolve problems with the TP4_COMPACT pinout, as seen in the TP4_multipair_VCU128 design.  Including LOC constraint for GTYs

# TO DO, test
- Test (with real events) the TP4_multipair_VCU128 design using the Single_ETU board.  This should work just the same as the TP4_RAW_VCU128 design that we've been using
- Test (with real events) the TP4_CRUNCHED_VCU128 design.  We've never really seen this work with real photons.  There are a lot of knobs to turn
- The HK data read from the ASIC seems to be wrong.  In TP4_RAW_VCU128 v12b I added support for the two-format HK scheme, but the values seem all wrong now (with hk_mode = 1).  Did this ever work?
