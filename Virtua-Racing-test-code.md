## Contents


The following disassembly comes from the final part of the SVP code in Virtua Racing (E). It contains LOTS of test code that seems to be testing crucial areas of the external circuitry around the DSP inside the SVP code. In some cases it performs the same tests multiple times (i.e.: 255 times). Areas covered include:

- Reads from ROM from both the DSP and [Programmable Memory](External-registers-behavior).
- Writes to RAM Banks.
- Different write modes through Programmable memory (i.e.: overwrites).
- Writes from ROM to DRAM.
- Sync communication between SVP and MD through EXT0 and EXT3.

These tests are called by the MD side in the COMM TEST found in VR cartridge (they can be run by having a PAD with all button pressed - included 4 directional arrows - in the A connector while booting the game up).

*Note: some routines store what seems to be a status code in A register, 0001 meaning success and 0002 an error (0000 is also used).*
*Note 2: in some areas, two letters code are used like in Virtua Racing and the [Internal ROM](Internal-ROM), i.e.: "GO", "OK", or "T".*

## Disassembly

I haven't divided these in sections because I don't understand the purpose of some of these routines. But I've commented code as much as possible. Please take some of the following with a grain of salt.

*Note: I recommend copying this to a text editor if you're planning to take a deep look into this!*

```
c000	4EF9 													# this wasn't even in my disassembly, but it makes sense to me to have it here just in case it means anything
c001	0001
c002	8300
c003	0000
		
c004 -- 4C00 C200                   bra   0xc200 				# initial point of this set of tests?

c180 -- 46FC  													# M68000 code? definitely not SVP code
		2700
		7000
		2200
		2400
		2600
		2800
		2A00
		2C00
		2E00
		2040
		2240
		2440
		2640
		2840
		2A40
		2C40
		4E67
		4EF9
		0001
		B0D4 	

c200 -- 08E0 00E5                   ld    ext6, 0x00e5			# Read from ROM 0x00E5 / 0x01CA
c202 -- 08E0 0800                   ld    ext6, 0x0800
c204 -- 000C                        ld    -, ext4
c205 -- 003C                        ld    a, ext4
c206 -- A800 1C00                   and   a, 0x1c00				# AND it against 1C00
c208 -- 0FCB                        ld    B[0xcb], a 			# Store result RAMB[0xCB]
c209 -- 0840 0000                   ld    st, 0x0000
c20b -- 0083                        ld    ext0, a 				# Init process for EXT0, similar to the one in internal ROM (the latter is a bit more complex)
c20c -- 1EF8                        ld    r6, 0xf8 				# R6 points to area to store return addresses from subroutines and ST states
c20d -- 0D02 FFFC                   ld    (r6), 0xfffc 			# pointer to Reset Interrupt vector
c20f -- 0B32                        ld    a, ((r6)+!) 			# read value to do nothing with it :shrugs:
c210 -- 0B32                        ld    a, ((r6)+!) 			# same with int0
c211 -- 0B32                        ld    a, ((r6)+!) 			# same with int1
c212 -- 0B32                        ld    a, ((r6)+!)			# same with int2
c213 -- 0830 0000                   ld    a, 0x0000	
c215 -- 1430                        ld    r0, a
c216 -- 1431                        ld    r1, a
c217 -- 1432                        ld    r2, a
c218 -- 1530                        ld    r4, a
c219 -- 1531                        ld    r5, a
c21a -- 1EF8                        ld    r6, 0xf8 				# init values for pointer registers
c21b -- 08E0 83FA                   ld    ext6, 0x83fa
c21d -- 08E0 081C                   ld    ext6, 0x081c 			# rewriting interrupt vectors
c21f -- 00C0                        ld    ext4, -
c220 -- 0830 0860                   ld    a, 0x0860 			# A will be "bra always, ..."
c222 -- 00C3                        ld    ext4, a
c223 -- 08C0 C8F6                   ld    ext4, 0xc8f6			# IE0 = bra always, 0xC8F6
c225 -- 00C3                        ld    ext4, a
c226 -- 08C0 C906                   ld    ext4, 0xc906 			# IE1 = bra always, 0xC906
c228 -- 00C3                        ld    ext4, a
c229 -- 08C0 C912                   ld    ext4, 0xc912			# IE2 = bra always, 0xC912
c22b -- 0830 0000                   ld    a, 0x0000
c22d -- 0FF8                        ld    B[0xf8], a 			# clear B[F8->FB]
c22e -- 0FF9                        ld    B[0xf9], a
c22f -- 0FFA                        ld    B[0xfa], a
c230 -- 0FFB                        ld    B[0xfb], a
c231 -- 0840 0000                   ld    st, 0x0000
c233 -- 030A                        ld    -, (r6--)
c234 -- 0D02 C238                   ld    (r6), 0xc238 			# point of return for next subroutine is 0xC238
c236 -- 0860 C289                   bra   0xc289 				# subroutine in C289

																# The following three routines seem to be callbacks from other routines, checking results
c238 -- 0013                        ld    x, a
c239 -- 0830 FFFF                   ld    a, 0xffff 			
c23b -- E001                        eor   a, x
c23c -- 4D50 C265                   bra   z, 0xc265				# if A = FFFF, jump to 0xC265

c23e -- 0830 474F                   ld    a, 0x474f 			
c240 -- E001                        eor   a, x
c241 -- 4D50 C26E                   bra   z, 0xc26e				# if A = "GO", jump to 0xC26E

c243 -- 0830 5356                   ld    a, 0x5356 			
c245 -- E001                        eor   a, x
c246 -- 4D50 C251                   bra   z, 0xc251				# if A = "SV", jump to 0xC251

c248 -- 0031                        ld    a, x
c249 -- A800 FF00                   and   a, 0xff00
c24b -- E800 5400                   eor   a, 0x5400				
c24d -- 4D50 C255                   bra   z, 0xc255			    # if A = "T" jump to 0xC255
c24f -- 0860 C233                   bra   0xc233				# otherwise jump to 0xC233
c251 -- 0830 4F4B                   ld    a, 0x4f4b
c253 -- 0860 C267                   bra   0xc267				# jump to C267 with A = "OK"

c255 -- 0031                        ld    a, x
c256 -- A800 00FF                   and   a, 0x00ff
c258 -- 8003                        add   a, a
c259 -- 8800 C27D                   add   a, 0xc27d 			
c25b -- 030A                        ld    -, (r6--)
c25c -- 0D02 C25F                   ld    (r6), 0xc25f
c25e -- 0063                        bra   a 					# base jump site C27D, with an offset in last byte of A (copied from X), return to C25F

c25f -- A800 00FF                   and   a, 0x00ff
c261 -- C800 5300                   or    a, 0x5300 			
c263 -- 0860 C267                   bra   0xc267				# jump to C267, write "T" in high byte of A

c265 -- 0830 0000                   ld    a, 0x0000				# if coming through here, A is cleaned up
c267 -- 030A                        ld    -, (r6--)
c268 -- 0D02 C26C                   ld    (r6), 0xc26c
c26a -- 0860 C299                   bra   0xc299				# jump to C299, A="OK" if coming from C253, return point C26C
c26c -- 0860 C233                   bra   0xc233 				# then jump to C233

c26e -- 0830 4F4B                   ld    a, 0x4f4b 			# "OK"
c270 -- 030A                        ld    -, (r6--)
c271 -- 0D02 C275                   ld    (r6), 0xc275
c273 -- 0860 C299                   bra   0xc299				# jump to C299, return address C275
c275 -- 0860 C275                   bra   0xc275				# infinite loop!

c277 -- 0830 0000                   ld    a, 0x0000
c279 -- 036E                        bra   (r6++) 				# jump back to offset with A = 0

c27a -- 0830 FFFF                   ld    a, 0xffff
c27c -- 036E                        bra   (r6++)				# jump back to offset with A = FFFF

																# The following routines are set to copy stuff from ROM to IRAM
c27d -- 0860 C5A3                   bra   0xc5a3				
c27f -- 0860 C5F2                   bra   0xc5f2 				# ROM check routine
c281 -- 0860 C739                   bra   0xc739
c283 -- 0860 C2A3                   bra   0xc2a3 				# MD-SVP sync routine
c285 -- 0860 C7BF                   bra   0xc7bf
c287 -- 0860 C277                   bra   0xc277 				# call back from this set of routines

c289 -- 030A                        ld    -, (r6--)				# turn back to avoid writing over return address
c28a -- 0542                        ld    (r6), st 				# store state
c28b -- 030A                        ld    -, (r6--)
c28c -- 0512                        ld    (r6), x 				# so now r6 -> X, then ST and then return address
c28d -- 0840 0000                   ld    st, 0x0000
c28f -- 0038                        ld    a, ext0
c290 -- A800 0002                   and   a, 0x0002
c292 -- 4D50 C28F                   bra   z, 0xc28f				# wait until MD side has written something
c294 -- 001B                        ld    x, ext3 				# get value written by MD in X 
c295 -- 0031                        ld    a, x
c296 -- 031E                        ld    x, (r6++) 			# get back X, ST, and jump back to address 0xC238
c297 -- 034E                        ld    st, (r6++)
c298 -- 036E                        bra   (r6++)

c299 -- 030A                        ld    -, (r6--) 			
c29a -- 0532                        ld    (r6), a 				# r6 points to previous A value and then return address
c29b -- 0840 0000                   ld    st, 0x0000
c29d -- 0038                        ld    a, ext0
c29e -- E800 0000                   eor   a, 0x0000 			# I think this is intending to erase MD access flag from XST State register
c2a0 -- 033E                        ld    a, (r6++)
c2a1 -- 00B3                        ld    ext3, a 				# restore A and send it to MD side
c2a2 -- 036E                        bra   (r6++)				# jump back to C26C

c2a3 -- 030A                        ld    -, (r6--)				# This whole area seems a sync routine between MD side and SVP
c2a4 -- 0512                        ld    (r6), x
c2a5 -- 030A                        ld    -, (r6--)
c2a6 -- 0522                        ld    (r6), y
c2a7 -- 030A                        ld    -, (r6--)
c2a8 -- 0542                        ld    (r6), st 				# r6 points to ST, Y, X and return address
c2a9 -- 0840 0060                   ld    st, 0x0060
c2ab -- 0830 0000                   ld    a, 0x0000
c2ad -- 0810 0000                   ld    x, 0x0000
c2af -- 0820 0000                   ld    y, 0x0000
c2b1 -- 08F0 0000                   ld    ext7, 0x0000
c2b3 -- 08E0 8000                   ld    ext6, 0x8000
c2b5 -- 08E0 0018                   ld    ext6, 0x0018			# Reads from DRAM, no auto-increment for EXT0
c2b7 -- 0008                        ld    -, ext0
c2b8 -- 08E0 0000                   ld    ext6, 0x0000
c2ba -- 08E0 0418                   ld    ext6, 0x0418
c2bc -- 0080                        ld    ext0, - 				# Writes to EXT0 in DRAM, overwrite
c2bd -- 08E0 FFFF                   ld    ext6, 0xffff
c2bf -- 08E0 0418                   ld    ext6, 0x0418
c2c1 -- 0090                        ld    ext1, -				# Writes to EXT1 to DRAM in bottom, overwrite
c2c2 -- 08E0 0000                   ld    ext6, 0x0000
c2c4 -- 08E0 0418                   ld    ext6, 0x0418
c2c6 -- 00A0                        ld    ext2, -				# Writes to EXT2 to DRAM start, overwrite
c2c7 -- 08E0 FFFF                   ld    ext6, 0xffff
c2c9 -- 08E0 0418                   ld    ext6, 0x0418
c2cb -- 00B0                        ld    ext3, - 				# EXT3 writes to DRAM bottom with overwrite
c2cc -- 0880 ABCD                   ld    ext0, 0xabcd 			# Writes to EXT0 abcd
c2ce -- 0840 0000                   ld    st, 0x0000			
c2d0 -- 0880 0000                   ld    ext0, 0x0000 			# Writing to XST State register - what does this do?
c2d2 -- 0880 0000                   ld    ext0, 0x0000 			# twice, for good measure
c2d4 -- 0840 0060                   ld    st, 0x0060
c2d6 -- 0082                        ld    ext0, y 				# Writes to ext0-ext3, y seems to have a value gotten from MD side (EXT3), introducing NOPs for waits
c2d7 -- 0092                        ld    ext1, y
c2d8 -- 00A2                        ld    ext2, y
c2d9 -- 00B2                        ld    ext3, y
c2da -- 0082                        ld    ext0, y
c2db -- 0092                        ld    ext1, y
c2dc -- 00A2                        ld    ext2, y
c2dd -- 00B2                        ld    ext3, y
c2de -- 0082                        ld    ext0, y
c2df -- 0092                        ld    ext1, y
c2e0 -- 00A2                        ld    ext2, y
c2e1 -- 00B2                        ld    ext3, y
c2e2 -- 0082                        ld    ext0, y
c2e3 -- 0092                        ld    ext1, y
c2e4 -- 00A2                        ld    ext2, y
c2e5 -- 00B2                        ld    ext3, y
c2e6 -- 0082                        ld    ext0, y
c2e7 -- 0092                        ld    ext1, y
c2e8 -- 00A2                        ld    ext2, y
c2e9 -- 00B2                        ld    ext3, y
c2ea -- 0082                        ld    ext0, y
c2eb -- 0092                        ld    ext1, y
c2ec -- 00A2                        ld    ext2, y
c2ed -- 00B2                        ld    ext3, y
c2ee -- 0082                        ld    ext0, y
c2ef -- 0092                        ld    ext1, y
c2f0 -- 00A2                        ld    ext2, y
c2f1 -- 00B2                        ld    ext3, y
c2f2 -- 0082                        ld    ext0, y
c2f3 -- 0092                        ld    ext1, y
c2f4 -- 00A2                        ld    ext2, y
c2f5 -- 00B2                        ld    ext3, y
c2f6 -- 0000                        nop
c2f7 -- 0000                        nop
c2f8 -- 0082                        ld    ext0, y
c2f9 -- 0000                        nop
c2fa -- 0000                        nop
c2fb -- 0092                        ld    ext1, y
c2fc -- 0000                        nop
c2fd -- 0000                        nop
c2fe -- 00A2                        ld    ext2, y
c2ff -- 0000                        nop
c300 -- 0000                        nop
c301 -- 00B2                        ld    ext3, y
c302 -- 0000                        nop
c303 -- 0000                        nop
c304 -- 0082                        ld    ext0, y
c305 -- 0000                        nop
c306 -- 0000                        nop
c307 -- 0092                        ld    ext1, y
c308 -- 0000                        nop
c309 -- 0000                        nop
c30a -- 00A2                        ld    ext2, y
c30b -- 0000                        nop
c30c -- 0000                        nop
c30d -- 00B2                        ld    ext3, y
c30e -- 0000                        nop
c30f -- 0000                        nop
c310 -- 0082                        ld    ext0, y
c311 -- 0000                        nop
c312 -- 0000                        nop
c313 -- 0092                        ld    ext1, y
c314 -- 0000                        nop
c315 -- 0000                        nop
c316 -- 00A2                        ld    ext2, y
c317 -- 0000                        nop
c318 -- 0000                        nop
c319 -- 00B2                        ld    ext3, y
c31a -- 0000                        nop
c31b -- 0000                        nop
c31c -- 0082                        ld    ext0, y
c31d -- 0000                        nop
c31e -- 0000                        nop
c31f -- 0092                        ld    ext1, y
c320 -- 0000                        nop
c321 -- 0000                        nop
c322 -- 00A2                        ld    ext2, y
c323 -- 0000                        nop
c324 -- 0000                        nop
c325 -- 00B2                        ld    ext3, y
c326 -- 0000                        nop
c327 -- 0000                        nop
c328 -- 0000                        nop
c329 -- 0082                        ld    ext0, y
c32a -- 0000                        nop
c32b -- 0000                        nop
c32c -- 0000                        nop
c32d -- 0092                        ld    ext1, y
c32e -- 0000                        nop
c32f -- 0000                        nop
c330 -- 0000                        nop
c331 -- 00A2                        ld    ext2, y
c332 -- 0000                        nop
c333 -- 0000                        nop
c334 -- 0000                        nop
c335 -- 00B2                        ld    ext3, y
c336 -- 0000                        nop
c337 -- 0000                        nop
c338 -- 0000                        nop
c339 -- 0082                        ld    ext0, y
c33a -- 0000                        nop
c33b -- 0000                        nop
c33c -- 0000                        nop
c33d -- 0092                        ld    ext1, y
c33e -- 0000                        nop
c33f -- 0000                        nop
c340 -- 0000                        nop
c341 -- 00A2                        ld    ext2, y
c342 -- 0000                        nop
c343 -- 0000                        nop
c344 -- 0000                        nop
c345 -- 00B2                        ld    ext3, y
c346 -- 0000                        nop
c347 -- 0000                        nop
c348 -- 0000                        nop
c349 -- 0082                        ld    ext0, y
c34a -- 0000                        nop
c34b -- 0000                        nop
c34c -- 0000                        nop
c34d -- 0092                        ld    ext1, y
c34e -- 0000                        nop
c34f -- 0000                        nop
c350 -- 0000                        nop
c351 -- 00A2                        ld    ext2, y
c352 -- 0000                        nop
c353 -- 0000                        nop
c354 -- 0000                        nop
c355 -- 00B2                        ld    ext3, y
c356 -- 0000                        nop
c357 -- 0000                        nop
c358 -- 0000                        nop
c359 -- 0082                        ld    ext0, y
c35a -- 0000                        nop
c35b -- 0000                        nop
c35c -- 0000                        nop
c35d -- 0092                        ld    ext1, y
c35e -- 0000                        nop
c35f -- 0000                        nop
c360 -- 0000                        nop
c361 -- 00A2                        ld    ext2, y
c362 -- 0000                        nop
c363 -- 0000                        nop
c364 -- 0000                        nop
c365 -- 00B2                        ld    ext3, y
c366 -- 0000                        nop
c367 -- 0000                        nop
c368 -- 0000                        nop
c369 -- 0000                        nop
c36a -- 0082                        ld    ext0, y
c36b -- 0000                        nop
c36c -- 0000                        nop
c36d -- 0000                        nop
c36e -- 0000                        nop
c36f -- 0092                        ld    ext1, y
c370 -- 0000                        nop
c371 -- 0000                        nop
c372 -- 0000                        nop
c373 -- 0000                        nop
c374 -- 00A2                        ld    ext2, y
c375 -- 0000                        nop
c376 -- 0000                        nop
c377 -- 0000                        nop
c378 -- 0000                        nop
c379 -- 00B2                        ld    ext3, y
c37a -- 0000                        nop
c37b -- 0000                        nop
c37c -- 0000                        nop
c37d -- 0000                        nop
c37e -- 0082                        ld    ext0, y
c37f -- 0000                        nop
c380 -- 0000                        nop
c381 -- 0000                        nop
c382 -- 0000                        nop
c383 -- 0092                        ld    ext1, y
c384 -- 0000                        nop
c385 -- 0000                        nop
c386 -- 0000                        nop
c387 -- 0000                        nop
c388 -- 00A2                        ld    ext2, y
c389 -- 0000                        nop
c38a -- 0000                        nop
c38b -- 0000                        nop
c38c -- 0000                        nop
c38d -- 00B2                        ld    ext3, y
c38e -- 0000                        nop
c38f -- 0000                        nop
c390 -- 0000                        nop
c391 -- 0000                        nop
c392 -- 0082                        ld    ext0, y
c393 -- 0000                        nop
c394 -- 0000                        nop
c395 -- 0000                        nop
c396 -- 0000                        nop
c397 -- 0092                        ld    ext1, y
c398 -- 0000                        nop
c399 -- 0000                        nop
c39a -- 0000                        nop
c39b -- 0000                        nop
c39c -- 00A2                        ld    ext2, y
c39d -- 0000                        nop
c39e -- 0000                        nop
c39f -- 0000                        nop
c3a0 -- 0000                        nop
c3a1 -- 00B2                        ld    ext3, y
c3a2 -- 0000                        nop
c3a3 -- 0000                        nop
c3a4 -- 0000                        nop
c3a5 -- 0000                        nop
c3a6 -- 0082                        ld    ext0, y
c3a7 -- 0000                        nop
c3a8 -- 0000                        nop
c3a9 -- 0000                        nop
c3aa -- 0000                        nop
c3ab -- 0092                        ld    ext1, y
c3ac -- 0000                        nop
c3ad -- 0000                        nop
c3ae -- 0000                        nop
c3af -- 0000                        nop
c3b0 -- 00A2                        ld    ext2, y
c3b1 -- 0000                        nop
c3b2 -- 0000                        nop
c3b3 -- 0000                        nop
c3b4 -- 0000                        nop
c3b5 -- 00B2                        ld    ext3, y
c3b6 -- 0000                        nop
c3b7 -- 0000                        nop
c3b8 -- 0000                        nop
c3b9 -- 0000                        nop
c3ba -- 0000                        nop
c3bb -- 0082                        ld    ext0, y
c3bc -- 0000                        nop
c3bd -- 0000                        nop
c3be -- 0000                        nop
c3bf -- 0000                        nop
c3c0 -- 0000                        nop
c3c1 -- 0092                        ld    ext1, y
c3c2 -- 0000                        nop
c3c3 -- 0000                        nop
c3c4 -- 0000                        nop
c3c5 -- 0000                        nop
c3c6 -- 0000                        nop
c3c7 -- 00A2                        ld    ext2, y
c3c8 -- 0000                        nop
c3c9 -- 0000                        nop
c3ca -- 0000                        nop
c3cb -- 0000                        nop
c3cc -- 0000                        nop
c3cd -- 00B2                        ld    ext3, y
c3ce -- 0000                        nop
c3cf -- 0000                        nop
c3d0 -- 0000                        nop
c3d1 -- 0000                        nop
c3d2 -- 0000                        nop
c3d3 -- 0082                        ld    ext0, y
c3d4 -- 0000                        nop
c3d5 -- 0000                        nop
c3d6 -- 0000                        nop
c3d7 -- 0000                        nop
c3d8 -- 0000                        nop
c3d9 -- 0092                        ld    ext1, y
c3da -- 0000                        nop
c3db -- 0000                        nop
c3dc -- 0000                        nop
c3dd -- 0000                        nop
c3de -- 0000                        nop
c3df -- 00A2                        ld    ext2, y
c3e0 -- 0000                        nop
c3e1 -- 0000                        nop
c3e2 -- 0000                        nop
c3e3 -- 0000                        nop
c3e4 -- 0000                        nop
c3e5 -- 00B2                        ld    ext3, y
c3e6 -- 0000                        nop
c3e7 -- 0000                        nop
c3e8 -- 0000                        nop
c3e9 -- 0000                        nop
c3ea -- 0000                        nop
c3eb -- 0082                        ld    ext0, y
c3ec -- 0000                        nop
c3ed -- 0000                        nop
c3ee -- 0000                        nop
c3ef -- 0000                        nop
c3f0 -- 0000                        nop
c3f1 -- 0092                        ld    ext1, y
c3f2 -- 0000                        nop
c3f3 -- 0000                        nop
c3f4 -- 0000                        nop
c3f5 -- 0000                        nop
c3f6 -- 0000                        nop
c3f7 -- 00A2                        ld    ext2, y
c3f8 -- 0000                        nop
c3f9 -- 0000                        nop
c3fa -- 0000                        nop
c3fb -- 0000                        nop
c3fc -- 0000                        nop
c3fd -- 00B2                        ld    ext3, y
c3fe -- 0000                        nop
c3ff -- 0000                        nop
c400 -- 0000                        nop
c401 -- 0000                        nop
c402 -- 0000                        nop
c403 -- 0082                        ld    ext0, y
c404 -- 0000                        nop
c405 -- 0000                        nop
c406 -- 0000                        nop
c407 -- 0000                        nop
c408 -- 0000                        nop
c409 -- 0092                        ld    ext1, y
c40a -- 0000                        nop
c40b -- 0000                        nop
c40c -- 0000                        nop
c40d -- 0000                        nop
c40e -- 0000                        nop
c40f -- 00A2                        ld    ext2, y
c410 -- 0000                        nop
c411 -- 0000                        nop
c412 -- 0000                        nop
c413 -- 0000                        nop
c414 -- 0000                        nop
c415 -- 00B2                        ld    ext3, y
c416 -- 0000                        nop
c417 -- 0000                        nop
c418 -- 0000                        nop
c419 -- 0000                        nop
c41a -- 0000                        nop
c41b -- 0000                        nop
c41c -- 0082                        ld    ext0, y
c41d -- 0000                        nop
c41e -- 0000                        nop
c41f -- 0000                        nop
c420 -- 0000                        nop
c421 -- 0000                        nop
c422 -- 0000                        nop
c423 -- 0092                        ld    ext1, y
c424 -- 0000                        nop
c425 -- 0000                        nop
c426 -- 0000                        nop
c427 -- 0000                        nop
c428 -- 0000                        nop
c429 -- 0000                        nop
c42a -- 00A2                        ld    ext2, y
c42b -- 0000                        nop
c42c -- 0000                        nop
c42d -- 0000                        nop
c42e -- 0000                        nop
c42f -- 0000                        nop
c430 -- 0000                        nop
c431 -- 00B2                        ld    ext3, y
c432 -- 0000                        nop
c433 -- 0000                        nop
c434 -- 0000                        nop
c435 -- 0000                        nop
c436 -- 0000                        nop
c437 -- 0000                        nop
c438 -- 0082                        ld    ext0, y
c439 -- 0000                        nop
c43a -- 0000                        nop
c43b -- 0000                        nop
c43c -- 0000                        nop
c43d -- 0000                        nop
c43e -- 0000                        nop
c43f -- 0092                        ld    ext1, y
c440 -- 0000                        nop
c441 -- 0000                        nop
c442 -- 0000                        nop
c443 -- 0000                        nop
c444 -- 0000                        nop
c445 -- 0000                        nop
c446 -- 00A2                        ld    ext2, y
c447 -- 0000                        nop
c448 -- 0000                        nop
c449 -- 0000                        nop
c44a -- 0000                        nop
c44b -- 0000                        nop
c44c -- 0000                        nop
c44d -- 00B2                        ld    ext3, y
c44e -- 0000                        nop
c44f -- 0000                        nop
c450 -- 0000                        nop
c451 -- 0000                        nop
c452 -- 0000                        nop
c453 -- 0000                        nop
c454 -- 0082                        ld    ext0, y
c455 -- 0000                        nop
c456 -- 0000                        nop
c457 -- 0000                        nop
c458 -- 0000                        nop
c459 -- 0000                        nop
c45a -- 0000                        nop
c45b -- 0092                        ld    ext1, y
c45c -- 0000                        nop
c45d -- 0000                        nop
c45e -- 0000                        nop
c45f -- 0000                        nop
c460 -- 0000                        nop
c461 -- 0000                        nop
c462 -- 00A2                        ld    ext2, y
c463 -- 0000                        nop
c464 -- 0000                        nop
c465 -- 0000                        nop
c466 -- 0000                        nop
c467 -- 0000                        nop
c468 -- 0000                        nop
c469 -- 00B2                        ld    ext3, y
c46a -- 0000                        nop
c46b -- 0000                        nop
c46c -- 0000                        nop
c46d -- 0000                        nop
c46e -- 0000                        nop
c46f -- 0000                        nop
c470 -- 0082                        ld    ext0, y
c471 -- 0000                        nop
c472 -- 0000                        nop
c473 -- 0000                        nop
c474 -- 0000                        nop
c475 -- 0000                        nop
c476 -- 0000                        nop
c477 -- 0092                        ld    ext1, y
c478 -- 0000                        nop
c479 -- 0000                        nop
c47a -- 0000                        nop
c47b -- 0000                        nop
c47c -- 0000                        nop
c47d -- 0000                        nop
c47e -- 00A2                        ld    ext2, y
c47f -- 0000                        nop
c480 -- 0000                        nop
c481 -- 0000                        nop
c482 -- 0000                        nop
c483 -- 0000                        nop
c484 -- 0000                        nop
c485 -- 00B2                        ld    ext3, y
c486 -- 0000                        nop
c487 -- 0000                        nop
c488 -- 0000                        nop
c489 -- 0000                        nop
c48a -- 0000                        nop
c48b -- 0000                        nop
c48c -- 0000                        nop
c48d -- 0082                        ld    ext0, y
c48e -- 0000                        nop
c48f -- 0000                        nop
c490 -- 0000                        nop
c491 -- 0000                        nop
c492 -- 0000                        nop
c493 -- 0000                        nop
c494 -- 0000                        nop
c495 -- 0092                        ld    ext1, y
c496 -- 0000                        nop
c497 -- 0000                        nop
c498 -- 0000                        nop
c499 -- 0000                        nop
c49a -- 0000                        nop
c49b -- 0000                        nop
c49c -- 0000                        nop
c49d -- 00A2                        ld    ext2, y
c49e -- 0000                        nop
c49f -- 0000                        nop
c4a0 -- 0000                        nop
c4a1 -- 0000                        nop
c4a2 -- 0000                        nop
c4a3 -- 0000                        nop
c4a4 -- 0000                        nop
c4a5 -- 00B2                        ld    ext3, y
c4a6 -- 0000                        nop
c4a7 -- 0000                        nop
c4a8 -- 0000                        nop
c4a9 -- 0000                        nop
c4aa -- 0000                        nop
c4ab -- 0000                        nop
c4ac -- 0000                        nop
c4ad -- 0082                        ld    ext0, y
c4ae -- 0000                        nop
c4af -- 0000                        nop
c4b0 -- 0000                        nop
c4b1 -- 0000                        nop
c4b2 -- 0000                        nop
c4b3 -- 0000                        nop
c4b4 -- 0000                        nop
c4b5 -- 0092                        ld    ext1, y
c4b6 -- 0000                        nop
c4b7 -- 0000                        nop
c4b8 -- 0000                        nop
c4b9 -- 0000                        nop
c4ba -- 0000                        nop
c4bb -- 0000                        nop
c4bc -- 0000                        nop
c4bd -- 00A2                        ld    ext2, y
c4be -- 0000                        nop
c4bf -- 0000                        nop
c4c0 -- 0000                        nop
c4c1 -- 0000                        nop
c4c2 -- 0000                        nop
c4c3 -- 0000                        nop
c4c4 -- 0000                        nop
c4c5 -- 00B2                        ld    ext3, y
c4c6 -- 0000                        nop
c4c7 -- 0000                        nop
c4c8 -- 0000                        nop
c4c9 -- 0000                        nop
c4ca -- 0000                        nop
c4cb -- 0000                        nop
c4cc -- 0000                        nop
c4cd -- 0082                        ld    ext0, y
c4ce -- 0000                        nop
c4cf -- 0000                        nop
c4d0 -- 0000                        nop
c4d1 -- 0000                        nop
c4d2 -- 0000                        nop
c4d3 -- 0000                        nop
c4d4 -- 0000                        nop
c4d5 -- 0092                        ld    ext1, y
c4d6 -- 0000                        nop
c4d7 -- 0000                        nop
c4d8 -- 0000                        nop
c4d9 -- 0000                        nop
c4da -- 0000                        nop
c4db -- 0000                        nop
c4dc -- 0000                        nop
c4dd -- 00A2                        ld    ext2, y
c4de -- 0000                        nop
c4df -- 0000                        nop
c4e0 -- 0000                        nop
c4e1 -- 0000                        nop
c4e2 -- 0000                        nop
c4e3 -- 0000                        nop
c4e4 -- 0000                        nop
c4e5 -- 00B2                        ld    ext3, y
c4e6 -- 0000                        nop
c4e7 -- 0000                        nop
c4e8 -- 0000                        nop
c4e9 -- 0000                        nop
c4ea -- 0000                        nop
c4eb -- 0000                        nop
c4ec -- 0000                        nop
c4ed -- 0082                        ld    ext0, y
c4ee -- 0000                        nop
c4ef -- 0000                        nop
c4f0 -- 0000                        nop
c4f1 -- 0000                        nop
c4f2 -- 0000                        nop
c4f3 -- 0000                        nop
c4f4 -- 0000                        nop
c4f5 -- 0092                        ld    ext1, y
c4f6 -- 0000                        nop
c4f7 -- 0000                        nop
c4f8 -- 0000                        nop
c4f9 -- 0000                        nop
c4fa -- 0000                        nop
c4fb -- 0000                        nop
c4fc -- 0000                        nop
c4fd -- 00A2                        ld    ext2, y
c4fe -- 0000                        nop
c4ff -- 0000                        nop
c500 -- 0000                        nop
c501 -- 0000                        nop
c502 -- 0000                        nop
c503 -- 0000                        nop
c504 -- 0000                        nop
c505 -- 00B2                        ld    ext3, y
c506 -- 0000                        nop
c507 -- 0000                        nop
c508 -- 0000                        nop
c509 -- 0000                        nop
c50a -- 0000                        nop
c50b -- 0000                        nop
c50c -- 0000                        nop
c50d -- 0000                        nop
c50e -- 0082                        ld    ext0, y
c50f -- 0000                        nop
c510 -- 0000                        nop
c511 -- 0000                        nop
c512 -- 0000                        nop
c513 -- 0000                        nop
c514 -- 0000                        nop
c515 -- 0000                        nop
c516 -- 0000                        nop
c517 -- 0092                        ld    ext1, y
c518 -- 0000                        nop
c519 -- 0000                        nop
c51a -- 0000                        nop
c51b -- 0000                        nop
c51c -- 0000                        nop
c51d -- 0000                        nop
c51e -- 0000                        nop
c51f -- 0000                        nop
c520 -- 00A2                        ld    ext2, y
c521 -- 0000                        nop
c522 -- 0000                        nop
c523 -- 0000                        nop
c524 -- 0000                        nop
c525 -- 0000                        nop
c526 -- 0000                        nop
c527 -- 0000                        nop
c528 -- 0000                        nop
c529 -- 00B2                        ld    ext3, y
c52a -- 0000                        nop
c52b -- 0000                        nop
c52c -- 0000                        nop
c52d -- 0000                        nop
c52e -- 0000                        nop
c52f -- 0000                        nop
c530 -- 0000                        nop
c531 -- 0000                        nop
c532 -- 0082                        ld    ext0, y
c533 -- 0000                        nop
c534 -- 0000                        nop
c535 -- 0000                        nop
c536 -- 0000                        nop
c537 -- 0000                        nop
c538 -- 0000                        nop
c539 -- 0000                        nop
c53a -- 0000                        nop
c53b -- 0092                        ld    ext1, y
c53c -- 0000                        nop
c53d -- 0000                        nop
c53e -- 0000                        nop
c53f -- 0000                        nop
c540 -- 0000                        nop
c541 -- 0000                        nop
c542 -- 0000                        nop
c543 -- 0000                        nop
c544 -- 00A2                        ld    ext2, y
c545 -- 0000                        nop
c546 -- 0000                        nop
c547 -- 0000                        nop
c548 -- 0000                        nop
c549 -- 0000                        nop
c54a -- 0000                        nop
c54b -- 0000                        nop
c54c -- 0000                        nop
c54d -- 00B2                        ld    ext3, y
c54e -- 0000                        nop
c54f -- 0000                        nop
c550 -- 0000                        nop
c551 -- 0000                        nop
c552 -- 0000                        nop
c553 -- 0000                        nop
c554 -- 0000                        nop
c555 -- 0000                        nop
c556 -- 0082                        ld    ext0, y
c557 -- 0000                        nop
c558 -- 0000                        nop
c559 -- 0000                        nop
c55a -- 0000                        nop
c55b -- 0000                        nop
c55c -- 0000                        nop
c55d -- 0000                        nop
c55e -- 0000                        nop
c55f -- 0092                        ld    ext1, y
c560 -- 0000                        nop
c561 -- 0000                        nop
c562 -- 0000                        nop
c563 -- 0000                        nop
c564 -- 0000                        nop
c565 -- 0000                        nop
c566 -- 0000                        nop
c567 -- 0000                        nop
c568 -- 00A2                        ld    ext2, y
c569 -- 0000                        nop
c56a -- 0000                        nop
c56b -- 0000                        nop
c56c -- 0000                        nop
c56d -- 0000                        nop
c56e -- 0000                        nop
c56f -- 0000                        nop
c570 -- 0000                        nop
c571 -- 00B2                        ld    ext3, y
c572 -- 0000                        nop
c573 -- 0000                        nop
c574 -- 0000                        nop
c575 -- 0000                        nop
c576 -- 0000                        nop
c577 -- 0000                        nop
c578 -- 0000                        nop
c579 -- 0000                        nop
c57a -- 0082                        ld    ext0, y
c57b -- 0000                        nop
c57c -- 0000                        nop
c57d -- 0000                        nop
c57e -- 0000                        nop
c57f -- 0000                        nop
c580 -- 0000                        nop
c581 -- 0000                        nop
c582 -- 0000                        nop
c583 -- 0092                        ld    ext1, y
c584 -- 0000                        nop
c585 -- 0000                        nop
c586 -- 0000                        nop
c587 -- 0000                        nop
c588 -- 0000                        nop
c589 -- 0000                        nop
c58a -- 0000                        nop
c58b -- 0000                        nop
c58c -- 00A2                        ld    ext2, y
c58d -- 0000                        nop
c58e -- 0000                        nop
c58f -- 0000                        nop
c590 -- 0000                        nop
c591 -- 0000                        nop
c592 -- 0000                        nop
c593 -- 0000                        nop
c594 -- 0000                        nop
c595 -- 00B2                        ld    ext3, y
c596 -- 0038                        ld    a, ext0  			# Then reads from EXT0, supposedly a PM in this moment?
c597 -- E800 EEEE                   eor   a, 0xeeee 		# value has to match 0xEEEE to continue this section
c599 -- 4D50 C59D                   bra   z, 0xc59d			# if sync is ok, go to C59D
c59b -- 4C00 C2CE                   bra   0xc2ce			# otherwise we run these writes to the ext registers again

c59d -- 034E                        ld    st, (r6++)
c59e -- 032E                        ld    y, (r6++)
c59f -- 031E                        ld    x, (r6++)
c5a0 -- 0830 0001                   ld    a, 0x0001
c5a2 -- 036E                        bra   (r6++) 			# bring back ST, Y, X and A = 0001, return to 


c5a3 -- 0830 C5A7                   ld    a, 0xc5a7
c5a5 -- 0860 C8DA                   bra   0xc8da			# set parameters for IRAM write:
c5a7 -- C5AA 												# origin C5AA 
c5a8 -- 0048 												# when copied jump to IRAM[0048]
c5a9 -- 0000

c5aa -- 030A                        ld    -, (r6--)
c5ab -- 0512                        ld    (r6), x
c5ac -- 030A                        ld    -, (r6--)
c5ad -- 0522                        ld    (r6), y
c5ae -- 030A                        ld    -, (r6--)
c5af -- 0542                        ld    (r6), st 			# Store ST, Y, and X
c5b0 -- 0840 0060                   ld    st, 0x0060
c5b2 -- 0810 000A                   ld    x, 0x000a
c5b4 -- 030A                        ld    -, (r6--)
c5b5 -- 0512                        ld    (r6), x 			# Also store X = 000A
c5b6 -- 030A                        ld    -, (r6--)
c5b7 -- 0D02 0011                   ld    (r6), 0x0011 		# IRAM return address
c5b9 -- 0860 0028                   bra   0x0028 			# jump to IRAM, with return address 0011

c5bb -- E800 0001                   eor   a, 0x0001
c5bd -- 4C50 0021                   bra   nz, 0x0021 		# if A isn't 0001, go to IRAM 0021

c5bf -- 033E                        ld    a, (r6++)
c5c0 -- 2800 0001                   sub   a, 0x0001
c5c2 -- 0013                        ld    x, a
c5c3 -- 4C50 000A                   bra   nz, 0x000a 		# Some counter and a possible loop in IRAM 0x000A

c5c5 -- 034E                        ld    st, (r6++)
c5c6 -- 032E                        ld    y, (r6++)
c5c7 -- 031E                        ld    x, (r6++)
c5c8 -- 0830 0001                   ld    a, 0x0001
c5ca -- 036E                        bra   (r6++) 			# Restore ST, X, Y, and set A = 0001. Go back to wherever we came from

c5cb -- 031E                        ld    x, (r6++)
c5cc -- 034E                        ld    st, (r6++)
c5cd -- 032E                        ld    y, (r6++)
c5ce -- 031E                        ld    x, (r6++)
c5cf -- 0830 0002                   ld    a, 0x0002 		# Restore X, ST, Y and X again? and anyway, A = 0002. Are A values operation descriptors?
c5d1 -- 036E                        bra   (r6++)			# go back to wherever we came from

c5d2 -- 1800                        ld    r0, 0x00 			# ROM checker routine, checking that values read from PMs and the internal DSP mem reader - this seems to be run in IRAM 0034
c5d3 -- 0C00 0400                   ld    (r0), 0x0400
c5d5 -- 08E0 0400                   ld    ext6, 0x0400
c5d7 -- 08E0 0800                   ld    ext6, 0x0800 		
c5d9 -- 0009                        ld    -, ext1 			# reading from address 0x400 (initial game code) through EXT1
c5da -- 0810 7C00                   ld    x, 0x7c00 		# number of loops (64Kwords - each loop is two reads from ROM)
c5dc -- 08F0 0000                   ld    ext7, 0x0000		# I don't know if this is restoring EXT6
c5de -- 0039                        ld    a, ext1
c5df -- EA00                        eor   a, ((r0)+!) 		# comparing with internal reads through the DSP mem reader
c5e0 -- 4C50 0045                   bra   nz, 0x0045 		# if they don't match, jump to 0045
c5e2 -- 0039                        ld    a, ext1
c5e3 -- EA00                        eor   a, ((r0)+!)
c5e4 -- 4C50 0045                   bra   nz, 0x0045 		# same thing
c5e6 -- 0031                        ld    a, x
c5e7 -- 2800 0001                   sub   a, 0x0001 		# loop dec
c5e9 -- 0013                        ld    x, a
c5ea -- 4C50 0034                   bra   nz, 0x0034		# loop back

c5ec -- 0830 0001                   ld    a, 0x0001
c5ee -- 036E                        bra   (r6++)			# return back to caller, with A identifier = 0001

c5ef -- 0830 0002                   ld    a, 0x0002
c5f1 -- 036E                        bra   (r6++)			# return back to caller, with A identifier = 0002

c5f2 -- 0830 C5F6                   ld    a, 0xc5f6
c5f4 -- 0860 C8DA                   bra   0xc8da 			# jump to IRAM write routine, with params:
c5f6 -- C5F9 												# routine to write in C5F9
c5f7 -- 0140 												# jump address after copy: IRAM[0140]
c5f8 -- 0000

c5f9 -- 030A                        ld    -, (r6--)
c5fa -- 0512                        ld    (r6), x
c5fb -- 030A                        ld    -, (r6--)
c5fc -- 0522                        ld    (r6), y
c5fd -- 030A                        ld    -, (r6--)
c5fe -- 0542                        ld    (r6), st
c5ff -- 0840 0060                   ld    st, 0x0060
c601 -- 0810 0004                   ld    x, 0x0004
c603 -- 030A                        ld    -, (r6--)
c604 -- 0512                        ld    (r6), x
c605 -- 030A                        ld    -, (r6--)
c606 -- 0D02 0011                   ld    (r6), 0x0011
c608 -- 0860 0032                   bra   0x0032			# call to ROM check routine, with possible return code of IRAM 0x0011

c60a -- E800 0001                   eor   a, 0x0001
c60c -- 4C50 0026                   bra   nz, 0x0026 		# was this called with A = 0001, if not go to IRAM 0026
c60e -- 033E                        ld    a, (r6++)
c60f -- 2800 0001                   sub   a, 0x0001
c611 -- 0013                        ld    x, a
c612 -- 4C50 000A                   bra   nz, 0x000a 		# possible loop, jump back to 000A

c614 -- 030A                        ld    -, (r6--)
c615 -- 0D02 0020                   ld    (r6), 0x0020
c617 -- 0860 0127                   bra   0x0127 			# jump to IRAM 0127, with possible return point of 0020?

c619 -- 034E                        ld    st, (r6++)
c61a -- 032E                        ld    y, (r6++)
c61b -- 031E                        ld    x, (r6++)
c61c -- 0830 0001                   ld    a, 0x0001
c61e -- 036E                        bra   (r6++) 			# A = 0001, jump to whatever we came from with X, Y and ST restored

c61f -- 031E                        ld    x, (r6++)
c620 -- 030A                        ld    -, (r6--)
c621 -- 0D02 002C                   ld    (r6), 0x002c
c623 -- 0860 0127                   bra   0x0127 			# jump to IRAM 0127

c625 -- 034E                        ld    st, (r6++)
c626 -- 032E                        ld    y, (r6++)
c627 -- 031E                        ld    x, (r6++)
c628 -- 0830 0002                   ld    a, 0x0002
c62a -- 036E                        bra   (r6++) 			# restore X, Y, ST, jump to wherever we came from with A = 0002

c62b -- 030A                        ld    -, (r6--)
c62c -- 0D02 0037                   ld    (r6), 0x0037
c62e -- 0860 0127                   bra   0x0127 			# jump to IRAM 0x0127 with return address of 0x0037

c630 -- 08E0 0000                   ld    ext6, 0x0000
c632 -- 08E0 0818                   ld    ext6, 0x0818
c634 -- 0009                        ld    -, ext1 			# reading from DRAM, auto-increment
c635 -- 0810 4000                   ld    x, 0x4000 		# outer loop size
c637 -- 08F0 0000                   ld    ext7, 0x0000
c639 -- 0820 0004                   ld    y, 0x0004			# loop size, 4 reads
c63b -- 0039                        ld    a, ext1 			# read
c63c -- E800 0000                   eor   a, 0x0000 		# is it 0?
c63e -- 4C50 0124                   bra   nz, 0x0124 		# if not go back to 0124
c640 -- 0032                        ld    a, y
c641 -- 2800 0001                   sub   a, 0x0001
c643 -- 0023                        ld    y, a
c644 -- 4C50 0042                   bra   nz, 0x0042		# loop back - inner loop
c646 -- 0031                        ld    a, x
c647 -- 2800 0001                   sub   a, 0x0001
c649 -- 0013                        ld    x, a
c64a -- 4C50 0040                   bra   nz, 0x0040 		# loop back outer loop

c64c -- 08E0 0002                   ld    ext6, 0x0002		# this routine copies ROM data to DRAM
c64e -- 08E0 0800                   ld    ext6, 0x0800		
c650 -- 0008                        ld    -, ext0 			# reading from ROM[0002] through EXT0, autoincrement
c651 -- 08E0 0002                   ld    ext6, 0x0002
c653 -- 08E0 0818                   ld    ext6, 0x0818
c655 -- 0080                        ld    ext0, - 			# writing to DRAM[0002] through EXT0, autoincrement
c656 -- 0810 3FFE                   ld    x, 0x3ffe 		# outer loop size
c658 -- 08F0 0000                   ld    ext7, 0x0000
c65a -- 0820 0004                   ld    y, 0x0004 		# inner loop size
c65c -- 0038                        ld    a, ext0
c65d -- 0083                        ld    ext0, a 			# copy from ROM to DRAM
c65e -- 0032                        ld    a, y
c65f -- 2800 0001                   sub   a, 0x0001
c661 -- 0023                        ld    y, a
c662 -- 4C50 0063                   bra   nz, 0x0063 		# inner jump loop
c664 -- 0031                        ld    a, x
c665 -- 2800 0001                   sub   a, 0x0001
c667 -- 0013                        ld    x, a
c668 -- 4C50 0061                   bra   nz, 0x0061 		# outer jump loop

c66a -- 08E0 0002                   ld    ext6, 0x0002		# this routine seems to check the previous ROM-DRAM copy
c66c -- 08E0 0818                   ld    ext6, 0x0818
c66e -- 0008                        ld    -, ext0 			# reading from DRAM[0002] through EXT0 with auto-increment
c66f -- 08E0 0002                   ld    ext6, 0x0002
c671 -- 08E0 0800                   ld    ext6, 0x0800
c673 -- 0009                        ld    -, ext1 			# reading from ROM[0002] through EXT1 with auto-increment		
c674 -- 0810 3FFE                   ld    x, 0x3ffe			# outer loop size
c676 -- 08F0 0000                   ld    ext7, 0x0000
c678 -- 0820 0004                   ld    y, 0x0004 		# inner loop size
c67a -- 0039                        ld    a, ext1
c67b -- E008                        eor   a, ext0
c67c -- 4C50 0124                   bra   nz, 0x0124		# is data from DRAM correct? if not, jump to 0x0124
c67e -- 0032                        ld    a, y
c67f -- 2800 0001                   sub   a, 0x0001
c681 -- 0023                        ld    y, a
c682 -- 4C50 0081                   bra   nz, 0x0081 		# inner loop
c684 -- 0031                        ld    a, x
c685 -- 2800 0001                   sub   a, 0x0001
c687 -- 0013                        ld    x, a
c688 -- 4C50 007F                   bra   nz, 0x007f 		# outer loop

c68a -- 08E0 0002                   ld    ext6, 0x0002 		# checks writes with nibbles
c68c -- 08E0 0818                   ld    ext6, 0x0818
c68e -- 0080                        ld    ext0, - 			# writes to DRAM[0002] with autoincrement through EXT0
c68f -- 0810 2AA8                   ld    x, 0x2aa8 		# loop size
c691 -- 08F0 0000                   ld    ext7, 0x0000
c693 -- 0880 000F                   ld    ext0, 0x000f
c695 -- 0880 00FF                   ld    ext0, 0x00ff
c697 -- 0880 00F0                   ld    ext0, 0x00f0
c699 -- 0880 0FF0                   ld    ext0, 0x0ff0
c69b -- 0880 0F00                   ld    ext0, 0x0f00
c69d -- 0880 0F0F                   ld    ext0, 0x0f0f 		# weird values but whatever
c69f -- 0031                        ld    a, x
c6a0 -- 2800 0001                   sub   a, 0x0001
c6a2 -- 0013                        ld    x, a
c6a3 -- 4C50 009A                   bra   nz, 0x009a 		# loop!

c6a5 -- 08E0 0002                   ld    ext6, 0x0002 		# again, this routine checks the previous writes
c6a7 -- 08E0 0818                   ld    ext6, 0x0818
c6a9 -- 0008                        ld    -, ext0 			# writes to DRAM[0002] with autoincrement through EXT0
c6aa -- 0810 2AA8                   ld    x, 0x2aa8 		# loop size
c6ac -- 08F0 0000                   ld    ext7, 0x0000
c6ae -- 0038                        ld    a, ext0
c6af -- E800 000F                   eor   a, 0x000f 		
c6b1 -- 4C50 0124                   bra   nz, 0x0124		# first check
c6b3 -- 0038                        ld    a, ext0
c6b4 -- E800 00FF                   eor   a, 0x00ff
c6b6 -- 4C50 0124                   bra   nz, 0x0124 		# second check
c6b8 -- 0038                        ld    a, ext0
c6b9 -- E800 00F0                   eor   a, 0x00f0
c6bb -- 4C50 0124                   bra   nz, 0x0124 		# third check
c6bd -- 0038                        ld    a, ext0
c6be -- E800 0FF0                   eor   a, 0x0ff0 
c6c0 -- 4C50 0124                   bra   nz, 0x0124 		# fourth check
c6c2 -- 0038                        ld    a, ext0
c6c3 -- E800 0F00                   eor   a, 0x0f00
c6c5 -- 4C50 0124                   bra   nz, 0x0124 		# fifth check
c6c7 -- 0038                        ld    a, ext0
c6c8 -- E800 0F0F                   eor   a, 0x0f0f
c6ca -- 4C50 0124                   bra   nz, 0x0124 		# sixth check
c6cc -- 0031                        ld    a, x
c6cd -- 2800 0001                   sub   a, 0x0001
c6cf -- 0013                        ld    x, a
c6d0 -- 4C50 00B5                   bra   nz, 0x00b5 		# loop!

c6d2 -- 08E0 0002                   ld    ext6, 0x0002
c6d4 -- 08E0 0C18                   ld    ext6, 0x0c18
c6d6 -- 0080                        ld    ext0, - 			# writes to DRAM[0002] with autoincrement and overwrites
c6d7 -- 0810 2AA8                   ld    x, 0x2aa8			# loop size
c6d9 -- 08F0 0000                   ld    ext7, 0x0000
c6db -- 0880 000F                   ld    ext0, 0x000f
c6dd -- 0880 00FF                   ld    ext0, 0x00ff
c6df -- 0880 00F0                   ld    ext0, 0x00f0
c6e1 -- 0880 0FF0                   ld    ext0, 0x0ff0
c6e3 -- 0880 0F00                   ld    ext0, 0x0f00
c6e5 -- 0880 0F0F                   ld    ext0, 0x0f0f		# now this is using the overwrite mode, 0 nibbles won't be written
c6e7 -- 0031                        ld    a, x
c6e8 -- 2800 0001                   sub   a, 0x0001		
c6ea -- 0013                        ld    x, a
c6eb -- 4C50 00E2                   bra   nz, 0x00e2 		# loop back!

c6ed -- 08E0 0002                   ld    ext6, 0x0002		# checking the previous writes
c6ef -- 08E0 0818                   ld    ext6, 0x0818
c6f1 -- 0008                        ld    -, ext0
c6f2 -- 0810 2AA8                   ld    x, 0x2aa8 		# loop size
c6f4 -- 08F0 0000                   ld    ext7, 0x0000
c6f6 -- 0038                        ld    a, ext0
c6f7 -- E800 000F                   eor   a, 0x000f			# cheeecks
c6f9 -- 4C50 0124                   bra   nz, 0x0124
c6fb -- 0038                        ld    a, ext0
c6fc -- E800 00FF                   eor   a, 0x00ff
c6fe -- 4C50 0124                   bra   nz, 0x0124
c700 -- 0038                        ld    a, ext0
c701 -- E800 00F0                   eor   a, 0x00f0
c703 -- 4C50 0124                   bra   nz, 0x0124
c705 -- 0038                        ld    a, ext0
c706 -- E800 0FF0                   eor   a, 0x0ff0
c708 -- 4C50 0124                   bra   nz, 0x0124
c70a -- 0038                        ld    a, ext0
c70b -- E800 0F00                   eor   a, 0x0f00
c70d -- 4C50 0124                   bra   nz, 0x0124
c70f -- 0038                        ld    a, ext0
c710 -- E800 0F0F                   eor   a, 0x0f0f
c712 -- 4C50 0124                   bra   nz, 0x0124
c714 -- 0031                        ld    a, x
c715 -- 2800 0001                   sub   a, 0x0001			
c717 -- 0013                        ld    x, a
c718 -- 4C50 00FD                   bra   nz, 0x00fd		# loop back
c71a -- 0830 0001                   ld    a, 0x0001 		
c71c -- 036E                        bra   (r6++) 			# if we're done jump back to caller address, with A = 0001

c71d -- 0830 0002                   ld    a, 0x0002
c71f -- 036E                        bra   (r6++) 			# jump back to caller with A = 0002

c720 -- 030A                        ld    -, (r6--)			# this is a routine to clear the whole DRAM
c721 -- 0512                        ld    (r6), x
c722 -- 08E0 0000                   ld    ext6, 0x0000
c724 -- 08E0 0818                   ld    ext6, 0x0818
c726 -- 00C0                        ld    ext4, - 			# read from DRAM autoincrement
c727 -- 0830 4000                   ld    a, 0x4000 		# loop size
c729 -- 08F0 0000                   ld    ext7, 0x0000
c72b -- 0810 0000                   ld    x, 0x0000
c72d -- 00C1                        ld    ext4, x
c72e -- 00C1                        ld    ext4, x
c72f -- 00C1                        ld    ext4, x
c730 -- 00C1                        ld    ext4, x 			# clearing stuff
c731 -- 2800 0001                   sub   a, 0x0001
c733 -- 4C50 0134                   bra   nz, 0x0134 		# loop

c735 -- 0830 0000                   ld    a, 0x0000
c737 -- 031E                        ld    x, (r6++)
c738 -- 036E                        bra   (r6++) 			# go back with A = 0000

c739 -- 0840 0060                   ld    st, 0x0060
c73b -- 0820 0100                   ld    y, 0x0100 		# outer loop size
c73d -- 08E0 0000                   ld    ext6, 0x0000
c73f -- 08E0 0800                   ld    ext6, 0x0800
c741 -- 000C                        ld    -, ext4 			# reading from ROM autoincrement
c742 -- 08E0 8000                   ld    ext6, 0x8000
c744 -- 08E0 081C                   ld    ext6, 0x081c
c746 -- 00C0                        ld    ext4, - 			# writes to DRAM and autoincrement
c747 -- 0830 03F8                   ld    a, 0x03f8 		# loop size - mostly all IRAM besides interrupt vectors
c749 -- 08F0 0000                   ld    ext7, 0x0000
c74b -- 001C                        ld    x, ext4
c74c -- 00C1                        ld    ext4, x 			# copying ROM initial area to IRAM
c74d -- 2800 0001                   sub   a, 0x0001
c74f -- 4C50 C74B                   bra   nz, 0xc74b 		# loop back

c751 -- 1800                        ld    r0, 0x00
c752 -- 0C00 0000                   ld    (r0), 0x0000
c754 -- 0810 03F8                   ld    x, 0x03f8
c756 -- 08E0 0000                   ld    ext6, 0x0000
c758 -- 08E0 0800                   ld    ext6, 0x0800
c75a -- 000C                        ld    -, ext4			# reading from ROM area with autoincrement
c75b -- 003C                        ld    a, ext4			# read loop
c75c -- EA00                        eor   a, ((r0)+!) 		# compares with data gotten directly from DSP
c75d -- 4C50 C78C                   bra   nz, 0xc78c 		# jump to C78C if read error
c75f -- 0031                        ld    a, x
c760 -- 2800 0001                   sub   a, 0x0001
c762 -- 0013                        ld    x, a
c763 -- 4C50 C75B                   bra   nz, 0xc75b		# loop back to c75b

c765 -- 1800                        ld    r0, 0x00 			# IRAM copy routine
c766 -- 0C00 C78F                   ld    (r0), 0xc78f 		# copying code from C78F
c768 -- 08E0 8300                   ld    ext6, 0x8300
c76a -- 08E0 081C                   ld    ext6, 0x081c
c76c -- 00C0                        ld    ext4, - 			# writing to IRAM[300] with autoincrement
c76d -- 08F0 0000                   ld    ext7, 0x0000
c76f -- 0810 0080                   ld    x, 0x0080 		# loop size
c771 -- 0A30                        ld    a, ((r0)+!) 		# loop: read from ROM
c772 -- 00C3                        ld    ext4, a 			# copy to IRAM
c773 -- 0031                        ld    a, x
c774 -- 2800 0001                   sub   a, 0x0001 
c776 -- 0013                        ld    x, a
c777 -- 4C50 C771                   bra   nz, 0xc771 		# loop back to C771

c779 -- 1800                        ld    r0, 0x00
c77a -- 030A                        ld    -, (r6--)
c77b -- 0D02 C77F                   ld    (r6), 0xc77f
c77d -- 0860 0300                   bra   0x0300  			# execute code in IRAM[300] (the one we just copied) and go back to C77F when over
c77f -- 6800 0000                   cmp   a, 0x0000
c781 -- 4C50 C78C                   bra   nz, 0xc78c		# did we get a result of A = 0000? if not, go to C78C (error case)

c783 -- 0032                        ld    a, y
c784 -- 2800 0001                   sub   a, 0x0001
c786 -- 0023                        ld    y, a
c787 -- 4C50 C73D                   bra   nz, 0xc73d 		# outer loop (100 times)
c789 -- 0830 0001                   ld    a, 0x0001
c78b -- 036E                        bra   (r6++)			# if we got through here, go back with A = 0001 (success)

c78c -- 0830 0002                   ld    a, 0x0002
c78e -- 036E                        bra   (r6++)			# go back to wherever we came from if there was an error in reads from ROM, A = 0002 seems to mean error

c78f -- 08E0 0000                   ld    ext6, 0x0000 		# code to be copied to IRAM[300] by routine in C765
c791 -- 08E0 0800                   ld    ext6, 0x0800
c793 -- 000C                        ld    -, ext4
c794 -- 08E0 8000                   ld    ext6, 0x8000
c796 -- 08E0 081C                   ld    ext6, 0x081c
c798 -- 00C0                        ld    ext4, - 			# copying ROM area[0000] to IRAM[0000]
c799 -- 0830 0300                   ld    a, 0x0300			# 300 words
c79b -- 08F0 0000                   ld    ext7, 0x0000
c79d -- 001C                        ld    x, ext4
c79e -- 00C1                        ld    ext4, x
c79f -- 2800 0001                   sub   a, 0x0001
c7a1 -- 4C50 030E                   bra   nz, 0x030e 		# loop back

c7a3 -- 1800                        ld    r0, 0x00 			# this is checking the previous write to IRAM
c7a4 -- 0C00 0000                   ld    (r0), 0x0000
c7a6 -- 0810 0300                   ld    x, 0x0300 		# loop size
c7a8 -- 08E0 0000                   ld    ext6, 0x0000
c7aa -- 08E0 0800                   ld    ext6, 0x0800
c7ac -- 000C                        ld    -, ext4
c7ad -- 003C                        ld    a, ext4 			# reads from ROM area
c7ae -- EA00                        eor   a, ((r0)+!)
c7af -- 4C50 032C                   bra   nz, 0x032c 		# if error, jump to 032C
c7b1 -- 0031                        ld    a, x
c7b2 -- 2800 0001                   sub   a, 0x0001
c7b4 -- 0013                        ld    x, a
c7b5 -- 4C50 031E                   bra   nz, 0x031e		# loop back

c7b7 -- 0830 0000                   ld    a, 0x0000
c7b9 -- 036E                        bra   (r6++)			# go back to wherever we were called with A = 0000 (not bad?)
c7ba -- 036E                        bra   (r6++)			# another jump meant to be used with a different value for A?

c7bb -- 0830 FFFF                   ld    a, 0xffff
c7bd -- 036E                        bra   (r6++) 			
c7be -- 036E                        bra   (r6++)			# same thing

c7bf -- 0830 C7C3                   ld    a, 0xc7c3
c7c1 -- 0860 C8DA                   bra   0xc8da 			# jump to IRAM write routine, with params:
c7c3 -- C7C6 												# origin = C7C6
c7c4 -- 0114												# jump to 114 when finished
c7c5 -- 0000

c7c6 -- 030A                        ld    -, (r6--)
c7c7 -- 0512                        ld    (r6), x
c7c8 -- 030A                        ld    -, (r6--)
c7c9 -- 0522                        ld    (r6), y
c7ca -- 030A                        ld    -, (r6--)
c7cb -- 0542                        ld    (r6), st 			# backup ST, Y and X
c7cc -- 0840 0060                   ld    st, 0x0060
c7ce -- 0810 000A                   ld    x, 0x000a 		# loop size?
c7d0 -- 030A                        ld    -, (r6--)
c7d1 -- 0512                        ld    (r6), x
c7d2 -- 030A                        ld    -, (r6--)
c7d3 -- 0D02 0011                   ld    (r6), 0x0011 		# again writing A and 0x0001 to r6 previous positions
c7d5 -- 0860 0028                   bra   0x0028 			# jump to IRAM[28]
c7d7 -- E800 0001                   eor   a, 0x0001
c7d9 -- 4C50 0021                   bra   nz, 0x0021 		# did we get a return value of 0001 (success)? if not, jump to IRAM[0021]
c7db -- 033E                        ld    a, (r6++)
c7dc -- 2800 0001                   sub   a, 0x0001
c7de -- 0013                        ld    x, a
c7df -- 4C50 000A                   bra   nz, 0x000a 		# loop back
c7e1 -- 034E                        ld    st, (r6++)
c7e2 -- 032E                        ld    y, (r6++)
c7e3 -- 031E                        ld    x, (r6++)
c7e4 -- 0830 0001                   ld    a, 0x0001
c7e6 -- 036E                        bra   (r6++) 			# restore X, Y, ST, set A to success code 0001 and go back

c7e7 -- 031E                        ld    x, (r6++)
c7e8 -- 034E                        ld    st, (r6++)
c7e9 -- 032E                        ld    y, (r6++)
c7ea -- 031E                        ld    x, (r6++)
c7eb -- 0830 0002                   ld    a, 0x0002
c7ed -- 036E                        bra   (r6++) 			# failure case, return back with A = 0002 and setting back X, Y and ST

c7ee -- 1800                        ld    r0, 0x00 			# Checking reads from ROM in SVP area
c7ef -- 1910                        ld    r1, 0x10
c7f0 -- 1A20                        ld    r2, 0x20
c7f1 -- 1C00                        ld    r4, 0x00
c7f2 -- 1D10                        ld    r5, 0x10
c7f3 -- 0C00 0400                   ld    (r0), 0x0400
c7f5 -- 0C01 0400                   ld    (r1), 0x0400
c7f7 -- 0C02 0400                   ld    (r2), 0x0400
c7f9 -- 0D00 0400                   ld    (r4), 0x0400
c7fb -- 0D01 0400                   ld    (r5), 0x0400 		# we're going to be checking stuff 4 times
c7fd -- 08E0 0400                   ld    ext6, 0x0400
c7ff -- 08E0 0800                   ld    ext6, 0x0800
c801 -- 0009                        ld    -, ext1 			# reading from SVP area of the ROM with autoincrement through EXT1
c802 -- 0810 F7FF                   ld    x, 0xf7ff 		# loop size
c804 -- 08F0 0000                   ld    ext7, 0x0000
c806 -- 0029                        ld    y, ext1
c807 -- 0032                        ld    a, y
c808 -- EA00                        eor   a, ((r0)+!) 		# check ROM data
c809 -- 4C50 0111                   bra   nz, 0x0111 		# if bad, go to 0x0111
c80b -- 0032                        ld    a, y
c80c -- EA01                        eor   a, ((r1)+!) 		# again
c80d -- 4C50 0111                   bra   nz, 0x0111
c80f -- 0032                        ld    a, y
c810 -- EA02                        eor   a, ((r2)+!) 		# again
c811 -- 4C50 0111                   bra   nz, 0x0111
c813 -- 0032                        ld    a, y
c814 -- EB00                        eor   a, ((r4)+!) 		# again 
c815 -- 4C50 0111                   bra   nz, 0x0111
c817 -- 0032                        ld    a, y
c818 -- EB01                        eor   a, ((r5)+!) 		# and another one
c819 -- 4C50 0111                   bra   nz, 0x0111
c81b -- 0031                        ld    a, x
c81c -- 2800 0001                   sub   a, 0x0001
c81e -- 0013                        ld    x, a
c81f -- 4C50 0040                   bra   nz, 0x0040 		# loop back

c821 -- 1800                        ld    r0, 0x00
c822 -- 1332                        ld    a, r6
c823 -- 0430                        ld    (r0), a
c824 -- 1E20                        ld    r6, 0x20 			# backup r6 (return address probably) and point to 0x20
c825 -- 0D02 0400                   ld    (r6), 0x0400
c827 -- 08E0 0400                   ld    ext6, 0x0400
c829 -- 08E0 0800                   ld    ext6, 0x0800
c82b -- 0009                        ld    -, ext1 			# reading from SVP area in the ROM
c82c -- 0810 F7FF                   ld    x, 0xf7ff 		# loop size
c82e -- 08F0 0000                   ld    ext7, 0x0000
c830 -- 0039                        ld    a, ext1
c831 -- EB02                        eor   a, ((r6)+!)
c832 -- 4D50 0072                   bra   z, 0x0072 		# check, if correct data jump to 0072
c834 -- 0230                        ld    a, (r0)			
c835 -- 1532                        ld    r6, a
c836 -- 4C00 0111                   bra   0x0111 			# error case, back up r6 and go back to 0x0111
c838 -- 0031                        ld    a, x
c839 -- 2800 0001                   sub   a, 0x0001
c83b -- 0013                        ld    x, a
c83c -- 4C50 006A                   bra   nz, 0x006a 		# loop back!
c83e -- 0230                        ld    a, (r0)
c83f -- 1532                        ld    r6, a 			# back up r6

c840 -- 08E0 8000                   ld    ext6, 0x8000
c842 -- 08E0 0818                   ld    ext6, 0x0818
c844 -- 0090                        ld    ext1, -
c845 -- 08E0 8000                   ld    ext6, 0x8000
c847 -- 08E0 0818                   ld    ext6, 0x0818
c849 -- 0009                        ld    -, ext1 			# I didn't expect this, reading data from DRAM and writing it in the same place?
c84a -- 1C00                        ld    r4, 0x00
c84b -- 0810 0100                   ld    x, 0x0100 		# loop size
c84d -- 08F0 0000                   ld    ext7, 0x0000
c84f -- 033C                        ld    a, (r4++)			# caller puts stuff in r4 to check
c850 -- 0093                        ld    ext1, a
c851 -- 0031                        ld    a, x
c852 -- 2800 0001                   sub   a, 0x0001
c854 -- 0013                        ld    x, a
c855 -- 4C50 0089                   bra   nz, 0x0089 		# loop back

															# this part checks writes to internal DSP RAM from ROM (through PM)
c857 -- 1392                        ld    ext1, r6 			# write r6 address in DRAM
c858 -- 08E0 0000                   ld    ext6, 0x0000
c85a -- 08E0 0800                   ld    ext6, 0x0800
c85c -- 0008                        ld    -, ext0 			# reading ROM through EXT0 in autoincrement 
c85d -- 1800                        ld    r0, 0x00
c85e -- 1C00                        ld    r4, 0x00
c85f -- 0810 0100                   ld    x, 0x0100 		# loop size, checking stuff twice
c861 -- 08F0 0000                   ld    ext7, 0x0000
c863 -- 0038                        ld    a, ext0
c864 -- 0434                        ld    (r0+!), a
c865 -- 0534                        ld    (r4+!), a 		# reads from ROM through DSP, first 100 positions
c866 -- 0031                        ld    a, x
c867 -- 2800 0001                   sub   a, 0x0001
c869 -- 0013                        ld    x, a
c86a -- 4C50 009D                   bra   nz, 0x009d 		# loop back
c86c -- 0810 0100                   ld    x, 0x0100
c86e -- 0234                        ld    a, (r0+!)
c86f -- E304                        eor   a, (r4+!)
c870 -- 4C50 0103                   bra   nz, 0x0103 		# checking writes to RAM banks, if it fails jump to IRAM[103]
c872 -- 0031                        ld    a, x
c873 -- 2800 0001                   sub   a, 0x0001
c875 -- 0013                        ld    x, a
c876 -- 4C50 00A8                   bra   nz, 0x00a8 		# loop back to IRAM[a8]

c878 -- 08E0 1000                   ld    ext6, 0x1000
c87a -- 08E0 0800                   ld    ext6, 0x0800
c87c -- 0008                        ld    -, ext0 			# reading from ROM[1000] and autoincrement
c87d -- 1900                        ld    r1, 0x00
c87e -- 1D00                        ld    r5, 0x00
c87f -- 0810 0100                   ld    x, 0x0100 		# loop size
c881 -- 08F0 0000                   ld    ext7, 0x0000
c883 -- 0038                        ld    a, ext0
c884 -- 0435                        ld    (r1+!), a
c885 -- 0535                        ld    (r5+!), a 		# writing ROM data to both RAM banks
c886 -- 0031                        ld    a, x
c887 -- 2800 0001                   sub   a, 0x0001
c889 -- 0013                        ld    x, a
c88a -- 4C50 00BD                   bra   nz, 0x00bd 		# loop back to IRAM[0BD]

c88c -- 0810 0100                   ld    x, 0x0100			# loop size
c88e -- 0235                        ld    a, (r1+!)
c88f -- E305                        eor   a, (r5+!)
c890 -- 4C50 0103                   bra   nz, 0x0103 		# checking data we just wrote, if bad go to IRAM[103]
c892 -- 0031                        ld    a, x
c893 -- 2800 0001                   sub   a, 0x0001
c895 -- 0013                        ld    x, a
c896 -- 4C50 00C8                   bra   nz, 0x00c8 		# loop back

c898 -- 08E0 2000                   ld    ext6, 0x2000 		# same routine but copying from ROM[2000]
c89a -- 08E0 0800                   ld    ext6, 0x0800
c89c -- 0008                        ld    -, ext0
c89d -- 1A00                        ld    r2, 0x00
c89e -- 1E00                        ld    r6, 0x00
c89f -- 0810 0100                   ld    x, 0x0100 		# loop size
c8a1 -- 08F0 0000                   ld    ext7, 0x0000
c8a3 -- 0038                        ld    a, ext0
c8a4 -- 0436                        ld    (r2+!), a
c8a5 -- 0536                        ld    (r6+!), a
c8a6 -- 0031                        ld    a, x
c8a7 -- 2800 0001                   sub   a, 0x0001
c8a9 -- 0013                        ld    x, a
c8aa -- 4C50 00DD                   bra   nz, 0x00dd 		# loop back
c8ac -- 0810 0100                   ld    x, 0x0100
c8ae -- 0236                        ld    a, (r2+!)
c8af -- E306                        eor   a, (r6+!)
c8b0 -- 4C50 0103                   bra   nz, 0x0103 		# checking data we just wrote, jump to IRAM[103] for errors

c8b2 -- 0031                        ld    a, x 				# this seems as part of another loop routine?
c8b3 -- 2800 0001                   sub   a, 0x0001
c8b5 -- 0013                        ld    x, a
c8b6 -- 4C50 00E8                   bra   nz, 0x00e8 		# loop back

c8b8 -- 1C00                        ld    r4, 0x00 			# this seems as part of another loop routine
c8b9 -- 0810 0100                   ld    x, 0x0100			# loop size
c8bb -- 08F0 0000                   ld    ext7, 0x0000
c8bd -- 0039                        ld    a, ext1
c8be -- 053C                        ld    (r4++), a 		# copying to RAM bank B from wherever we configured this thing
c8bf -- 0031                        ld    a, x
c8c0 -- 2800 0001                   sub   a, 0x0001
c8c2 -- 0013                        ld    x, a
c8c3 -- 4C50 00F7                   bra   nz, 0x00f7 		# loop back to IRAM[F7]
c8c5 -- 1592                        ld    r6, ext1 			# after data copy, there seems to be a return address (there was a copy of r6 into one of these PMs before)
c8c6 -- 0830 0001                   ld    a, 0x0001
c8c8 -- 036E                        bra   (r6++) 			# success code (A=0001) and go back to whoever called us

c8c9 -- 1C00                        ld    r4, 0x00 			# another half-routine
c8ca -- 0810 0100                   ld    x, 0x0100 		# loop size
c8cc -- 08F0 0000                   ld    ext7, 0x0000
c8ce -- 0039                        ld    a, ext1 			# reading from EXT1
c8cf -- 053C                        ld    (r4++), a 		# copying it to RAM bank B
c8d0 -- 0031                        ld    a, x
c8d1 -- 2800 0001                   sub   a, 0x0001
c8d3 -- 0013                        ld    x, a
c8d4 -- 4C50 0108                   bra   nz, 0x0108 		# loop back
c8d6 -- 1592                        ld    r6, ext1 			# and copying return address
c8d7 -- 0830 0002                   ld    a, 0x0002
c8d9 -- 036E                        bra   (r6++) 			# going back with return code A = 0002 (wasn't this an error?)
								
															# IRAM copy routine - user places an initial ROM pointer in A. In that area there are three values:
															# the origin of the routine in ROM, the destination in IRAM, and a word 0000
c8da -- 1800                        ld    r0, 0x00 			
c8db -- 0430                        ld    (r0), a 			# caller should place into A the ROM address to read from
c8dc -- 08E0 8000                   ld    ext6, 0x8000
c8de -- 08E0 081C                   ld    ext6, 0x081c
c8e0 -- 00C0                        ld    ext4, - 			# Writing to IRAM with autoincrement
c8e1 -- 08F0 0000                   ld    ext7, 0x0000
c8e3 -- 0810 01FF                   ld    x, 0x01ff 		# loop size
c8e5 -- 0A30                        ld    a, ((r0)+!) 		
c8e6 -- 0023                        ld    y, a 				# read address to copy from ROM into Y
c8e7 -- 0A30                        ld    a, ((r0)+!)
c8e8 -- 0013                        ld    x, a
c8e9 -- 0A30                        ld    a, ((r0)+!) 		# write jump address to Y
c8ea -- 0420                        ld    (r0), y 			# writing ROM origin into RAM bank
c8eb -- 0023                        ld    y, a 				# 
c8ec -- 0A30                        ld    a, ((r0)+!) 		# reading from PRAM area
c8ed -- 00C3                        ld    ext4, a 			# into EXT4
c8ee -- 0031                        ld    a, x
c8ef -- 2800 0001                   sub   a, 0x0001
c8f1 -- 0013                        ld    x, a
c8f2 -- 4C50 C8EC                   bra   nz, 0xc8ec 		# loop back
c8f4 -- 1800                        ld    r0, 0x00
c8f5 -- 0062                        bra   y  				# jump to address (specified in the second word of parameters)

c8f6 -- 030A                        ld    -, (r6--) 		# INT0 handler
c8f7 -- 0542                        ld    (r6), st 			# backup ST
c8f8 -- 030A                        ld    -, (r6--)
c8f9 -- 0532                        ld    (r6), a 			# and A
c8fa -- 07F8                        ld    a, B[0xf8]
c8fb -- 8800 0001                   add   a, 0x0001
c8fd -- 0FF8                        ld    B[0xf8], a 		# counter for interrupt runs for INT0
c8fe -- 0830 0000                   ld    a, 0x0000
c900 -- 0FF9                        ld    B[0xf9], a
c901 -- 0FFA                        ld    B[0xfa], a 		# clear next values
c902 -- 033E                        ld    a, (r6++)
c903 -- 034E                        ld    st, (r6++)		# restore A and ST
c904 -- 9405                        setie
c905 -- 0065                        ret 					# set interrupts back on, and return

c906 -- 030A                        ld    -, (r6--) 		# INT1 handler (HBLANK in final VR cartridge)
c907 -- 0542                        ld    (r6), st
c908 -- 030A                        ld    -, (r6--)
c909 -- 0532                        ld    (r6), a 			# backup ST and A
c90a -- 07F9                        ld    a, B[0xf9]
c90b -- 8800 0001                   add   a, 0x0001
c90d -- 0FF9                        ld    B[0xf9], a 		# counter for interrupt runs for INT1
c90e -- 033E                        ld    a, (r6++)
c90f -- 034E                        ld    st, (r6++)
c910 -- 9405                        setie
c911 -- 0065                        ret 					# set interrupts back on, and return

c912 -- 030A                        ld    -, (r6--) 		# INT2 handler (possibly CLK signal in final VR cartridge)
c913 -- 0542                        ld    (r6), st
c914 -- 030A                        ld    -, (r6--)
c915 -- 0532                        ld    (r6), a 			# backup A and ST
c916 -- 07CF                        ld    a, B[0xcf] 		# what values are we checking here?
c917 -- 6800 00FF                   cmp   a, 0x00ff
c919 -- 4D50 C933                   bra   z, 0xc933 		# if 00FF, go to C933
c91b -- 6800 FF00                   cmp   a, 0xff00
c91d -- 4D50 C929                   bra   z, 0xc929 		# if FF00, go to C929
c91f -- 6800 F00F                   cmp   a, 0xf00f
c921 -- 4D50 C93D                   bra   z, 0xc93d 		# if F00F, go to C93D
c923 -- 07FA                        ld    a, B[0xfa]
c924 -- 8800 0001                   add   a, 0x0001
c926 -- 0FFA                        ld    B[0xfa], a 		# counter for INT2 runs?
c927 -- 4C00 C947                   bra   0xc947 			# go to C947 if we didn't get any of these values
c929 -- 0840 0020                   ld    st, 0x0020
c92b -- 0038                        ld    a, ext0
c92c -- 0083                        ld    ext0, a 			# auto-write to EXT0? (with ST=0020 it should behave as PM)
c92d -- 07CE                        ld    a, B[0xce] 		# another counter for INT2?
c92e -- 2800 0001                   sub   a, 0x0001
c930 -- 0FCE                        ld    B[0xce], a
c931 -- 4C00 C947                   bra   0xc947 			# jump to C947

c933 -- 0840 0020                   ld    st, 0x0020
c935 -- 0039                        ld    a, ext1
c936 -- 0093                        ld    ext1, a 			# auto-writes to EXT1?
c937 -- 07CE                        ld    a, B[0xce]
c938 -- 2800 0001                   sub   a, 0x0001 		# another counter decrement
c93a -- 0FCE                        ld    B[0xce], a
c93b -- 4C00 C947                   bra   0xc947 			# jump to C947

c93d -- 0840 0020                   ld    st, 0x0020
c93f -- 0038                        ld    a, ext0
c940 -- 0083                        ld    ext0, a 			# self-write in EXT0
c941 -- 0039                        ld    a, ext1
c942 -- 0093                        ld    ext1, a 			# self-write in EXT1
c943 -- 07CE                        ld    a, B[0xce]
c944 -- 2800 0001                   sub   a, 0x0001
c946 -- 0FCE                        ld    B[0xce], a 		# another counter decrement
c947 -- 033E                        ld    a, (r6++)
c948 -- 034E                        ld    st, (r6++)		# bring back A and ST
c949 -- 9405                        setie
c94a -- 0065                        ret 					# set interrupts back on, and return

c94b -- 0FFF                        ld    B[0xff], a 		# store A in RAM Bank B[FF]
c94c -- 0034                        ld    a, st
c94d -- 0FFE                        ld    B[0xfe], a 		# and ST in RAM Bank B[FE]
c94e -- 9003                        shl   a
c94f -- 9003                        shl   a
c950 -- 9003                        shl   a
c951 -- 9003                        shl   a
c952 -- 9003                        shl   a
c953 -- 9003                        shl   a
c954 -- 9003                        shl   a
c955 -- 9003                        shl   a
c956 -- 0FFD                        ld    B[0xfd], a 		# ST shifted left one whole byte into FD
c957 -- 9003                        shl   a
c958 -- 9003                        shl   a
c959 -- 9003                        shl   a
c95a -- 9003                        shl   a
c95b -- 9003                        shl   a
c95c -- 9003                        shl   a
c95d -- 9003                        shl   a
c95e -- 9003                        shl   a
c95f -- 0FFC                        ld    B[0xfc], a 		# and shifted one whole byte again into FC :shrugs:
c960 -- 0000                        nop
c961 -- 0000                        nop
c962 -- 0860 C962                   bra   0xc962 			# infinite loop

c964 -- 07FC                        ld    a, B[0xfc] 		# rotates values from ST above back right (doesn't make much sense to me, values should be totally discarded already :shrug")
c965 -- 9002                        shr   a
c966 -- 9002                        shr   a
c967 -- 9002                        shr   a
c968 -- 9002                        shr   a
c969 -- 9002                        shr   a
c96a -- 9002                        shr   a
c96b -- 9002                        shr   a
c96c -- 9002                        shr   a
c96d -- 07FD                        ld    a, B[0xfd] 		# rotating back one byte from ST register above
c96e -- 9002                        shr   a
c96f -- 9002                        shr   a
c970 -- 9002                        shr   a
c971 -- 9002                        shr   a
c972 -- 9002                        shr   a
c973 -- 9002                        shr   a
c974 -- 9002                        shr   a
c975 -- 9002                        shr   a
c976 -- 07FE                        ld    a, B[0xfe] 		
c977 -- 0043                        ld    st, a 			# bring back ST
c978 -- 07FF                        ld    a, B[0xff] 		# bring back A
c979 -- 036E                        bra   (r6++) 			# return to caller
```