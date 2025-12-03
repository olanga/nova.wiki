# Protocol Overview - probable

## Table 1: Header Breakdown

Offset | Bytes | Data Type | Value / Description
-- | -- | -- | --
0 | 1 | Hex | 0x81Start of Packet marker.
1-2 | 2 | u16 | Packet LengthCalculated as: 4+(Count×24).
3 | 1 | Hex | Command Type0x00 (Single) or 0x01 (Drill).
4-5 | 2 | u16 | Time / IDUsed as Timestamp (e.g., 15, 120) or Sequence ID.
6 | 1 | Hex | Mode (Seq/Rand)0x00 = Sequential0x01 = Random

## Table 2: Payload Breakdown (24 Bytes per Ball)
Offset | Bytes | Data Type | Parameter | Remarks
-- | -- | -- | -- | --
0-3 | 4 | u32 | Top Motor Speed |  
4-7 | 4 | u32 | Bottom Motor Speed |  
8-11 | 4 | f32 | Height |  
12-15 | 4 | f32 | Drop Point |  
16-19 | 4 | f32 | Frequency |  
20-23 | 4 | u32 | Repetitions |  





