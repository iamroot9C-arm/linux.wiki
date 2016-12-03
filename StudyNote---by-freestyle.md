===================================================================
  lwn.net issues
===================================================================

	- embedded linux conference
		http://events.linuxfoundation.org/events/archive/2016/embedded-linux-conference
	- The dynamic debugging interface
		https://lwn.net/Articles/434833/
	- Documentation/dynamic-debug-howto.txt
		https://lwn.net/Articles/434856/
	- dynamic debug
		https://lwn.net/Articles/286191/



===================================================================
  질문들
===================================================================

	- head.S부터 디버깅 하려면?
		(gdb) file vmlinux
		(gdb) target remote :1234
		(gdb) load vmlinux
		(gdb) b *0x80008000
		add-symbol-file arch/arm/boot/compressed/vmlinux <- 필요한가?

	- 부팅시 어디부터 실행되나?
		vmlinux uImage zImage …

	- atags / devicetree
		왜 devicetree인가?
	- coprocessor 명령어는 왜 필요한가?

	[aarch64 관련]
	- aarch64와 arm64 용어의 차이?
	  arm 공식 매뉴얼에서는 뭐라고 표현하는가?
	  커널에서는 어떤 표기를 사용하나?
	- arm64는 왜 mach, plat 디렉토리가 필요하지 않게 되었나?
	- arm64의 FVP, RTSM, Foundation Model은 무엇인가? qemu처럼 분석시 사용할 수 있나?



===================================================================
  QEMU with ddd
===================================================================

	GDB client using gdbremote protocol

	Advantages
	+ Qemu is open source and has gdbremote stub
	+ No “real” hardware required
	+ Good for testing generic kernel code, on many architectures
	+ Good environment for developing GDB linux awareness extensions
	Disadvantages
	- If your bug is SoC or board related it is unlikely to be useful


	toolschain download
		http://www.linaro.org/downloads/

		wget … / tar -xJf …
		sudo mkdir -p /opt/crosstools
		sudo mv gcc-linaro-5.3-2016.02-x86_64_arm-linux-gnueabihf /opt/crosstools
		export PATH=$PATH:/opt/crosstools/…/bin
		export CROSS_COMPILE=arm-linux-gnueabihf-

	1. make ARCH=arm vexpress_defconfig
	2. make ARCh=arm xconfig
	3. make ARCH=arm zImage -j8 -sw V=1 2>&1 > build.log
	4. make ARCH=arm vexpress-v2p-ca9.dtb

	QEMU
		git clone git://git.qemu.org/qemu.git qemu.git
		cd qemu.git
		./configure --target-list=aarch64-softmmu,arm-softmmu,arm-linux-user --enable-fdt
			ERROR: DTC (libfdt) version >= 1.4.0 not present. Your options:
		         (1) Preferred: Install the DTC (libfdt) devel package
		         (2) Fetch the DTC submodule, using:
		             git submodule update --init dtc	<——— 실행
		make


	[참고] http://www.bennee.com/~alex/blog/2014/05/09/running-linux-in-qemus-aarch64-system-emulation-mode/		

	qemu-system-arm -kernel arch/arm/boot/zImage -dtb arch/arm/boot/dts/vexpress-v2p-ca9.dtb -m 512 -M vexpress-a9 -cpu cortex-a9 -append "console=ttyAMA0"




	qemu linux build...
	http://imvoid.wordpress.com/2013/05/21/building-and-booting-linux-using-qemu/
	http://www.linuxforu.com/2011/06/qemu-for-embedded-systems-development-part-1/

	Debugging ARM programs inside QEMU
	http://balau82.wordpress.com/2010/08/17/debugging-arm-programs-inside-qemu/

	qemu build
	(enable-sdl을 위해 libsdl 제공하는 package 설치해야 함, target-list에서 softmmu와 arm-linux-user 차이점은?)
	$ ./configure --enable-sdl --disable-kvm --enable-debug --target-list="arm-softmmu arm-linux-user"
	$ make -j4
	$ make install



	qemu-system-arm -M vexpress-a9 -dtb ./arch/arm/boot/dts/vexpress-v2p-ca9.dtb -kernel ./arch/arm/boot/zImage -append "root=/dev/mmcblk0 console=ttyAMA0" -sd ../Images/RootFS.ext3 -serial stdio -s -S

	# qemu-system-arm -kernel arch/arm/boot/zImage -dtb ./rtsm_ve-cortex_a15x4.dtb -m 512 -M vexpress-a15 -serial stdio -append "console=ttyAMA0"

	$ qemu-system-aarch64 -m 512 -kernel linux-system-foundation.axf -hda saucy-arm64-multiarch.img

	https://balau82.wordpress.com/2012/03/31/compile-linux-kernel-3-2-for-arm-and-emulate-with-qemu/

	Running Linux in QEMU’s aarch64 system emulation mode
	http://www.bennee.com/~alex/blog/2014/05/09/running-linux-in-qemus-aarch64-system-emulation-mode/



===================================================================
  AArch64
===================================================================

	aarch64 memory model에 대한 파악
	https://www.kernel.org/doc/Documentation/arm64/memory.txt



	- 64bit OS에서  32bit application 수행시 어떻게 aarch32로 전환되어 수행되는가?
		process reset?
		mode control로 ?
	- Automatic event signaling ???
		This enables power-efficient, high-performance spinlocks.
	- Larger register files
		Thirty-one 64-bit general-purpose registers increase performance and reduce stack use.
		banked까지 포함???
	- Hardware-accelerated cryptography
		instruction이 제공???

	2016.05.14 chapter 2까지 리딩.

	hypervisor가 guest os를 


	Chapter 3.Fundamentals of ARMv8
	- Exception level : In ARMv8, execution occurs at one of four Exception levels.
	    In AArch64, the Exception level determines the level of privilege, in a similar way to the privilege levels defined in ARMv7. 
	- security states : ARMv8-A provides two security states, Secure and Non-secure. The Non-secure state is also referred to as the Normal World.
	- Execution States: The ARMv8 architecture defines two Execution States, AArch64 and AArch32.

	- In AArch64, the processor modes are mapped onto the Exception levels as in Figure 3-6.
	  As in ARMv7 (AArch32) when an exception is taken, the processor changes to the Exception level (mode) that supports the handling of the exception.

	To change between execution states at the same Exception level, you have to switch to a higher Exception level then return to the original Exception level.
		=> 같은 exception level에서 execution state를 바꾸려면 상위 EL로 올라갔다가 return 해야 한다.

	There are times when you must change the execution state of your system.
	This could be, for example, if you are running a 64-bit operating system, and want to run a 32-bit application at EL0. To do this, the system must change to AArch32.
	64비트 os에서 32비트 elf를 실행할 때, execution state를 32비트로 전환시켜야 할텐데, 그 작업을 수행하는 커널 코드는?


	
	2016.05.28 chapter 3까지 리딩.


	chapter 4.

	The selected Stack Pointer can be indicated by a suffix to the Exception level:
		t Indicates use of the SP0 Stack Pointer.
		h Indicates use of the SPx Stack Pointer.
	Note
	The t and h suffixes are based on the terminology of thread and handler, introduced in ARMv7-M.

	When in AArch64 at an Exception level other than EL0, the processor can use either:
	• A dedicated 64-bit stack pointer associated with that Exception level (SP_ELn).
	• The stack pointer associated with EL0 (SP_EL0).
	EL0 can only ever access SP_EL0.

	EL0는 SP_EL0만 접근 가능하다.

	Exception level		Options
	==================================
	EL0			EL0t
	EL1			EL1t, EL1h	; EL1t를 만든 이유가 뭘까? EL0의 SP를 접근하는 것인데…
	EL2			EL2t, EL2h
	EL3			EL3t, EL3h

	ERET 명령어로  exception에서 복귀해 돌아갈 때 SPSR_ELn이 PSTATE로 복사된다. 주소는 ELR_ELn에 저장된 주소부터 수행된다.

	Table 8-4 shows how the CPSR is replaced by named fields within PSTATE.
		MRS X0, NZCV


	* CP15 명령이 사라지고 system configuration register로 제어가능하다.
	In AArch64, system configuration is controlled through system registers, and accessed using MSR and MRS instructions.
	This contrasts with ARMv7-A, where such registers were typically accessed through coprocessor 15 (CP15) operations.
	The name of a register tells you the lowest Exception level that it can be accessed from.
	For example:
		• TTBR0_EL1 is accessible from EL1, EL2, and EL3.	// EL1 레지스터는 EL1, 2, 3에서 접근 가능.
		• TTBR0_EL2 is accessible from EL2 and EL3.


	aarch64로 빌드된 커널이 CONFIG_COMPAT일 경우 aarch32와 aarch64를 모두 지원한다.
		- elf header를 보고 변경시켜 주는 것인지?
		- system call 발생시키는 instruction을 decoding 해 판단하는 것인지?



	6.3.11 Synchronization primitives
		LDXR/STXR
		LDXRP/STXRP : to allow code to atomically update a location that spans two registers.
		LDAXR/STLXR

		CONFIG_ARM64_LSE_ATOMICS

	13.2.1 One-way barriers



	13.2 Barriers



	gcc -dM -E -xc /dev/null



	6.18
	5.1.2 Addressing
		Alignment checking



	6.25일에
	6.3 볼 차례

		zero extension
		sign extension
			            00 1010
			0000 0000 0000 1010

				11 1111 0001
			1111 1111 1111 0001

		x29 : fp
		x30 : lr
		sp, 따로, pc 따로


	7.2일
		8. porting A64 볼 차례

		* addressing mode
		  - offset mode
			LDR X0, [X1, X2, LSL, #3]
		  - pre-index
		    LDR X0, [X1, #8]!
		  - post-index
			LDR X0, [X1], #8
		  - pc-relative (new)
			LDR X0, <label>

		* ldar / stlr
		  - load-acquire
		  - store-release


	7.9
		
		9. The ABI for ARM 64-bit Architecture
		10.2.6 The Exception Syndrome Register


	7.16
		11.1까지.


	7.23
		armv8의 page granual
		vipt-nonaliasing

		A53, A57 비교
		Table 2-1 Comparison of ARMv8-A processors

		WA, RA (Write alloc, Read alloc) 설정하는 곳?
			다른 곳 설명을 보면 메모리 로케이션마다…

		11.4 PoC, PoU
			PoC : Point of Coherency
			PoU : Point of Unification

		11.5 Cache maintenance
			For each of these operations, you can select which of the entries the operation should apply to: 부터…

	7.30
		TLB 옵션으로 IS만 사용. 할 때가 있고 안 할 때가 있는데?

		inner shareable, outer shareable : http://infocenter.arm.com/help/index.jsp?topic=/com.arm.doc.den0024a/CEGDBEJE.html
		13.3.1
		https://community.arm.com/thread/4800
		https://community.arm.com/thread/3005
		http://events.linuxfoundation.org/sites/events/files/slides/weak-to-weedy.pdf
		https://community.arm.com/thread/5400
		https://www.arm.com/files/pdf/CacheCoherencyWhitepaper_6June2011.pdf

			The division between inner and outer is implementation defined, but typically the set of inner attributes is used by caches that are integrated
			into the processor, whereas the outer attributes are exported from the processor to the external memory bus and are therefore potentially used
			by cache hardware external to the core or cluster.

		local -> none shareable, is -> inner shareable
	     66 static inline void local_flush_tlb_all(void)
	     67 {
	     68     dsb(nshst);
	     69     asm("tlbi   vmalle1");
	     70     dsb(nsh);
	     71     isb();
	     72 }
	     73
	     74 static inline void flush_tlb_all(void)
	     75 {
	     76     dsb(ishst);
	     77     asm("tlbi   vmalle1is");
	     78     dsb(ish);
	     79     isb();
	     80 }

		12-6 페이지 볼 차례


			local_flush_tlb_all	asm("tlbi   vmalle1");
			flush_tlb_all		asm("tlbi   vmalle1is");

				=> inner가 따로 묶여 있는 경우에는 어떤 명령으로? 아니면 아예 명령을 내릴 필요가 없나?

	8.6
		TLB entry마다 지정하는 size가 다를텐데, 그것은 어떻게 구분되는지?
		VA | PA | attribute   <- attribute의 size 정보? VA?

		The ARMv8-A architecture provides a feature known as contiguous block entries to efficiently use TLB space.
		Translation table block entries each contain a contiguous bit. When set,			<-  여기서 말하는 block이란?
		this bit signals to the TLB that it can cache a single entry covering translations for multiple blocks. A lookup can
		index anywhere into an address range covered by a contiguous block. 
		
		제공하는 granule???
			Page Table은 granule 4KB, 16KB, 64KB (CONFIG_ARM64_4K_PAGES,16K, 64K)
			ID_AA64MMFR0_EL1에 레지스터 TGRAN에 세팅.

		config PGTABLE_LEVELS
		    int
		    default 2 if ARM64_16K_PAGES && ARM64_VA_BITS_36
		    default 2 if ARM64_64K_PAGES && ARM64_VA_BITS_42
		    default 3 if ARM64_64K_PAGES && ARM64_VA_BITS_48
		    default 3 if ARM64_4K_PAGES && ARM64_VA_BITS_39
		    default 3 if ARM64_16K_PAGES && ARM64_VA_BITS_47
		    default 4 if !ARM64_64K_PAGES && ARM64_VA_BITS_48


		우리 본 코드 기준
		arch/arm/kernel/head.S
			mcr p15, 0, r4, c2, c0, 0       @ load page table pointer

		arch/arm/mm/proc-v7.S
		__v7_ca9mp_setup:
			v7_ttb_setup r10, r4, r8, r5        @ TTBCR, TTBRx setup
				mcr p15, 0, \zero, c2, c0, 2    @ TTB control register
					// ARM B3.5.4 Selecting between TTBR0 and TTBR1, Short-descriptor translation table format
					// split을 0 to 2**(32-N)-1 (N은 0~7). 즉 2G 아래로만 split이 가능하다. 커널이 arm이 만들어 놓은 목적대로 ttbr0,1을 사용하지 않는 이유.
				ALT_SMP(orr \ttbr0, \ttbr0, #TTB_FLAGS_SMP)
				ALT_SMP(orr \ttbr1, \ttbr1, #TTB_FLAGS_SMP)
				mcr p15, 0, \ttbr1, c2, c0, 1   @ load TTB1			// ttb1만 저장한다. swapper_pg_dir 백업

		arch/arm/mm/proc-v7-2level.S
		ENTRY(cpu_v7_switch_mm)
		새로운 mm으로 context를 시작하기 위해 TTB0와 context ID를 설정한다.
		mcr p15, 0, r0, c2, c0, 0       @ set TTB 0					// context switch에서 ttbr0를 current->mm.pgd로 교체.


		arch/arm/include/asm/mmu_context.h
			check_and_switch_context			// Required during context switch to avoid speculative page table walking with the wrong TTBR.

		secondary_startup
			ldr r4, [r7, lr]            @ get secondary_data.pgdir		// __cpu_up에서 준비해둠
			ldr r8, [r7, lr]            @ get secondary_data.swapper_pg_dir
			adr lr, BSYM(__enable_mmu)      @ return address
			ARM(   add pc, r10, #PROCINFO_INITFUNC ) @ initialise processor	// __v7_proc __v7_ca9mp_setup에서 v7_ttb_setup r8을 ttbr1.
		__enable_mmu:
			secondary_startup에서 r4: idmap_pgd (__turn_mmu_on ~ cpu_v7_reset 영역에 대해서만 매핑, early_initcall(init_static_idmap)에서.), r8: swapper_pg_dir이 들어간다.
						idmap_pgd = pgd_alloc(&init_mm);	// init_static_idmap()에서 호출되며, kernel 영역과 IO 영역의 page table을 복사한다.
			r8을 넣어준 위치는?
			mcr p15, 0, r4, c2, c0, 0       @ load page table pointer (TTB 0에 저장)
			b __turn_mmu_on
				__secondary_switched					// secondary_startup에서 들어올 때.
					b   secondary_start_kernel
						cpu_switch_mm(mm->pgd, mm);		// init_mm의 pgd는 swapper_pg_dir.
							cpu_v7_switch_mm
								mcr p15, 0, r0, c2, c0, 0       @ set TTB 0

		[참고자료]
			https://lkml.org/lkml/2013/6/26/544
			http://elinux.org/Tims_Notes_on_ARM_memory_allocation


		12-7 페이지 보는 중. 챕터 12.2
			https://community.arm.com/thread/5400



	8.13
		64KB granule, 42-bit일 때 8192 entry.

		the page table entry refers to a 512MB page (it is a block descriptor).

		Because we have a 512MB page, bits [28:0] of the VA are taken to form PA[28:0]. 


		12.4.2 Effect of granule sizes on translation tables

		2level
		1. Granule과 VA를 먼저 설정한다.
			G=64KB, VA=42bit
		   VA의 [63:42]가 1이면 TTBR1, 0이면 TTBR0 
		2. contains 8192 64-bit page table entries, and is indexed via VA[41:29]. 
		   Bits [28:16] of the VA are used to index the level 3 page table entry.
		3. 64KB page [15:0]

			12.5.Virtual address cacheing 봄.

	9.3 

		TTBR0_EL2
		Holds the base address of the translation table for the stage 1 translation of memory accesses from EL2.

		VTTBR_EL2
		Holds the base address of the translation table for the stage 2 translation of memory accesses from Non-secure EL0 and EL1.
			Guest OS에서 넘어온 IPA에 대한 PT.
			VMID: The VMID for the translation table.

		
		The SCTLR_ELn bits can be cached in a TLB entry. Therefore, changing the bit in the SCTLR might not affect entries already in the TLBs. When modifying these bits, a TLB invalidate and ISB sequence is necessary. 

		SCR 레지스터의 This bit is permitted to be cached in a TLB. ???


		arch/arm64/kernel/process.c tpidr context switch시 스위칭
		arch/arm64/mm/kernel.c

		12주 완료.



	9.10
		ARM B2.8.2 memory type
		Strongly-ordered	Device-nGnRnE
		Device memory type	Device-nGnRE

		normal과 device 두 가지의 타입.
		“strongly ordered”와 device가 별 차이 없기 때문에 ARMv8에서는 없애버렸다.

		In addition to the memory type, attributes also provide control over cacheability, shareability, access, and execution permissions.
		Shareable and cache properties pertain only to Normal memory. Device regions are always deemed to be non-cacheable and outer-shareable. 


		The memory type is not directly encoded in the translation table entry.
		Instead, each block entry specifies a 3-bit index into a table of memory types.
		This table is stored in the Memory Attribute Indirection Register MAIR_ELn. 

		http://blog.tek-life.com/%E7%90%86%E8%A7%A3armv8-device-memory%E7%9A%84%E4%B8%89%E4%B8%AA%E5%B1%9E%E6%80%A7/
		This means that a DSB barrier, executed by the processor that performed the write to the No Early Write Acknowledgement location, completes only after the write has reached its endpoint in the memory system. Typically, this endpoint is a peripheral or physical memory.


		Load-Acquire (LDAR)
		All loads and stores that are after an LDAR in program order, and that match the shareability domain of the target address, must be observed after the LDAR.
			LDAR 다음의 모든 load와 store 명령들(target address와 shareability domain이 일치하는 것들)은 LDAR 다음에 관찰되게 한다.

		Store-Release (STLR)
		All loads and stores preceding an STLR that match the shareability domain of the target address, must be observed before the STLR.

		There are also exclusive versions of the above, LDAXR and STLXR, available.

		Unlike the data barrier instructions, which take a qualifier to control which shareability domains see the effect of the barrier,
		the LDAR and STLR instructions use the attribute of the address accessed.

		13.2.1 One-way barriers 보는 중
		page table entry에서 3bit가 MAIR의 index로 사용되는데, page table entry를 직접 확인해 봐야겠다.


	9.24
		p.1774 Attribute fields in stage 2 VMSAv8-64 Block and Page descriptors
		Lower attributes
			SH, bits[9:8]		Shareability field,
			MemAttr, bits[5:2]	Stage 2 memory attributes,
			see The memory region attributes for stage 2 translations, EL1&0 translation regime on page D4-1786.

		An LDAR instruction guarantees that any memory access instructions after the LDAR, are only visible after the load-acquire.
		A store-release guarantees that all earlier memory accesses are visible before the store-release
		becomes visible and that the store is visible to all parts of the system capable of storing cached data at the same time.
			store-release는 
			그와 동시에 … 캐시된 데이터를 저장할 수 있는 시스템의 모든 부분에 대해 store를 visible 하게 한다.


		*** VA length와 Page size가 지정되면 translation level이 결정된다.
			L1 Translation으로 지정할 수 있는 block의 크기는?

			Figure 12-6 Translation table control register
			The two-bit Translation Granule (TG) TG1 and TG0 fields give the granule size for kernel or user space respectively, 00=4KB, 01=16KB, 11=64KB.

		13.3 Memory Attribute

		14.
			MPIDR_EL1
				; PG에는 MPDIR_EL3도 써두었는데, ARMv8 ARM에는 그런 이름이 없다.
				; ATF에서 plat 코드에 mpdir aff0은 cpu id를, aff1은 cluster id를 읽어올 때 사용하고 있다.

		여기보는 중
		Interrupt handling can also be load balanced across cores. This can help improve performance or save energy. Balancing interrupts across cores or reserving cores for particular types of interrupts can result in reduced interrupt latency. This might also result in reduced cache use which helps improve performance.

	ARM p.1519
	On taking an exception to AArch64 state:
	• The PE state is saved in the SPSR_ELx at the Exception level the exception is taken to. See Saved Program Status Registers (SPSRs) on page D1-1506.
	• The preferred return address is saved in the ELR_ELx at the Exception level the exception is taken to. See Exception Link Registers (ELRs) on page D1-1509.
	• All of PSTATE.{D, A, I, F} are set to 1. See Process state, PSTATE on page D1-1511.
	• If the exception is a synchronous exception or an SError interrupt, information characterizing the reason for the exception is saved in the ESR_ELx at the Exception level the exception is taken to. See Use of the ESR_EL1, ESR_EL2, and ESR_EL3 on page D1-1521.
	• Execution moves to the target Exception level, and starts at the address defined by the exception vector. Which exception vector is used is also an indicator of whether the exception came from a lower Exception level or the current Exception level. See Exception vectors on page D1-1520.
	• The stack pointer register selected is the dedicated stack pointer register for the target Exception level. See The stack pointer registers on page D1-1505.

	D1.14 Asynchronous exception types, routing, masking and priorities
	p.1553


	10.01

		Timer
		CNTFRQ_EL0, Counter-timer Frequency register
			Holds the clock frequency of the system counter.
			It is only the register that is per-core
		CNTPCT_EL0, Counter-timer Physical Count register
			Holds the 64-bit physical count value.
		CNTKCTL_EL1 controls whether EL0 can access the system timer.


		SMP
			Symmetric Multi-Processing (SMP) is a software architecture that dynamically determines the roles of individual cores.
			Each core in the cluster has the same view of memory and of shared hardware.
		AMP
			An Asymmetric Multi-processing (AMP) system enables you to statically assign individual roles
			to a core within a cluster so that, in effect, you have separate cores, each performing separate jobs within each cluster. 


		14.3부터 볼차례…

	10.22
		shareability attribute는 어디에 있나?
			D4.3.3 Memory attribute fields in the VMSAv8-64 translation table format descriptors
			lower attributes 중 SH, bits[9:8].
			Table D4-36 SH[1:0] field encoding for Normal memory, VMSAv8-64 translation table format

			The ARMv8 processors use the MOESI protocol. 


		http://egloos.zum.com/studyfoss/v/5144244
		http://jake.dothome.co.kr/cache4/
		http://infocenter.arm.com/help/index.jsp?topic=/com.arm.doc.dai0425/ch03s12s01.html


		A write can only be performed if the cache line is in a Modified or Exclusive state.
		If it is in a Shared state, all other cached copies must be invalidated first. A write moves the line into a Modified state.
			=> O 일 때는?

		A cache can discard a shared line at any time, changing it to an Invalid state. A Modified line is written back first.
			=> O 일 때는?

		If a cache holds a line in a Modified state, reads from other caches in the system receive the updated data from the cache.
		Conventionally, this is achieved by first writing the data to main memory and then changing the cache line to a Shared state, before performing a read.
			=> core 0은 Modified -> Owned
			   core 1은 Invalid -> Shared

		A cache that has a line in an Exclusive state must move the line to a Shared state when another cache reads that line.
			=> E 이었지만 다른 cache가 읽어가면 S로 바꾼다.

		A Shared state might not be precise. If one cache discards a Shared line,
		another cache might not be aware that it can now move the line to an Exclusive state.
			=> S였다가 그것을 버릴 때, 다른 cache는 E로 바뀔 수 있는데, 모를 수 있다.


		ACP는 SCU에 연결.
		When the FPGA-based accelerator produces a new result, the data needs
		to be passed back to the processor as quickly as possible, so that the processor can update its view of the data.

		The Accelerator Coherency Port (ACP) is an optional AXI 64-bit slave port that can be connected to non-cached
		AXI master peripherals, such as a DMAengine or cryptographic engine.

		ARM Cortex-A9 processor-based SoC FPGAs include a feature called an Accelerator Coherency Port (ACP).
		Through the ACP, new data produced by an FPGA-based hardware accelerator is transferred directly to the
		processor’s L2 cache, via a low-latency direct connection (Figure 1). This operation is performed not just
		quickly, but coherently too.
		=> cache에 있으면 cache 데이터를 쓰겠다.


		cluster 간을 포함한 다른 master 사이의 cache coherence는 CCI-400으로 한다.

		Extending hardware coherency to a multi-cluster system requires a coherent bus protocol.
		The AMBA 4 ACE specification includes the AXI Coherency Extensions (ACE).
		The full ACE interface enables hardware coherency between clusters and enables an SMP operating system to run on many cores.


	10.29
		14.4.1 Compute subsystems and mobile applications 할 차례

		Idle state
		• Standby. - core is left powerf-up, and clock-gating. WFI나 WFE로 진입됨. retention과 유사. 
			The difference is evident to an external debugger and in hardware implementation,
		• Retention. (유지) - External Debug Request를 제외하고 standy와 유사하다.
		• Power down.
		• Dormant mode. (휴면)
			Dormant mode is an implementation of a power-down state. In dormant mode, the core logic is powered down, but the cache RAMs are left powered up. 
			Dormant mode is therefore much more likely to be useful in a single core environment rather than in a cluster.
		• Hotplug. - power down과 어떻게 다른가? 1,2번을 다 읽어도 확실하지 않은데, power down에서는 context를 저장하고 복원. hotplug는 secondary core 부팅하듯이..


		17. Security
		Only stage one translations are allowed in the Secure world and there is no TTBR1_EL3. 진짜? stage one만?
		The AArch64 EL1 translation table registers are not banked between security states and therefore the value of TTBR0_EL1, TTBR1_EL1,
		and TCR_EL1 must be saved and restored for each world as part of the Secure Monitor’s context switching operation. 


		17.1 TrustZone hardware architecture

			페이지 아래에서 밑에서 두 번째.
			TTBR1_EL3는 구조적으로 없다.
			TTBR0_EL1, TTBR1_EL1, and TCR_EL1 must be saved and restored for each world as part of the Secure Monitor’s context switching operation.
			

	11.05
		17 나머지.
			ARMv7은 SCR (Secure Configuration Register) 레지스터의 NS 비트 설정.
	
			ARM ARM B1.5 The Security Extensions
				Changing from Secure to Non-secure state


	* PERF/FTRACE 분석
			https://github.com/brendangregg/perf-tools

			ftrace, perf-events

			dtrace

		PERF
			http://www.brendangregg.com/perf.html
			https://perf.wiki.kernel.org/index.php/Main_Page
			https://www.youtube.com/watch?v=kWnx6eOGVYo
			
		책 - 주제에 해당하는 내용
			context switching
			timer (out of date - wheel)

		리눅스 API의 모든 것
		The Linux Programming Interface: A Linux and UNIX System Programming Handbook

		ftrace
		자격 증명 : 보안 관련된 것


==========================================================================================================================================================
kernel
2016.11.05 : trace basic
2016.11.12 : 광장
2016.11.19 : ftrace internal
		http://blog.daum.net/_blog/BlogTypeView.do?blogid=0YW8F&articleno=127&_bloghome_menu=recenttext


	* ftrace 기본 사용 방법

		mount -t debugfs nodev /sys/kernel/debug
		cd /sys/kernel/debug/tracing
		cat available_tracer
		echo function > ./current_tracer
		vi tracer
		echo function_graph > ./current_tracer


	* 커널에서 FTRACE 사용하기

		Makefile의 내용 : 컴파일러 옵션을 통해 배니어 코드를 사용

		ifdef CONFIG_FUNCTION_TRACER
		KBUILD_CFLAGS   += -pg
		ifdef CONFIG_DYNAMIC_FTRACE
			ifdef CONFIG_HAVE_C_RECORDMCOUNT
				BUILD_C_RECORDMCOUNT := y
				export BUILD_C_RECORDMCOUNT
			endif
		endif
		endif

	* [Linux Kernel Trace] 01_1 - ftrace 사용하기



		echo 'main(){}' | arm-linux-gnueabihf-gcc -x c -S -o output - -pg -static

		…
		main:
			push lr
			bl      __gnu_mcount_nc

		arch/arm64/kernel/stacktrace.c


		arch/arm/kernel/entry-common.S   : __gnu_mcount_nc
		arch/arm64/kernel/entry-ftrace.S : _mcount

		DYNAMIC_TRACE인 경우, nop을 타게 해뒀다가, tracer가 지정되면 nop을 바꿔치기 한다.
		arch/arm64/kernel/ftrace.c : ftrace_update_ftrace_func
			ftrace_stub

		mcount, tracepoint, kprobees

		- mcount : -pg를 통해 함수 호출시마다 bl _mount. arm의 경우 entry-common.S에 mcount 구현. tracer에 따라 동작
		- tracepoint : 
			https://www.kernel.org/doc/Documentation/trace/tracepoints.txt
			https://www.kernel.org/doc/Documentation/trace/tracepoint-analysis.txt
		- kprobes : __arm_kprobe() 함수를 호출하여 원래의 opcode를 breakpoint instruction (int3)으로 교체한다.
		  (kprobe, jprobe, kretprobe)

		
==========================================================================================================================================================





Page Reclaim
	ULK Ch.17

Block
	LKD Ch.14


buffer head : 하나의 버퍼에 대한 descriptor

block 단위로 io를 한다. buffer라고 하는

block : data를 read한 뒤나 write가 메모리에 pending 되어 있다.



struct bio, bio_vec

page cache : VFS 계층에서 디스크 접근을 최소화 하기 위해 한 번 접근한 디스크의 내용을 저장하고 있다.






o Architecture 구분
	Multi
	SMP : 두 개 이상의 동일한 프로세서가 하나의 메모리, I/O 디바이스, 인터럽트 등 자원을 공유하여 단일 시스템 버스를 통해 각각의 프로세서가 다른 프로그램을 실행하고, 다른 데이터를 처리하는 시스템.
		UMA  - 모든 프로세서가 동일한 메모리 버스를 공유하는 시스템.
		NUMA - non-uniform memory access
			http://en.wikipedia.org/wiki/Non-uniform_memory_access

			멀티프로세싱 시스템에서 지역적으로 메모리를 공유하여 bottleneck
			NUMA SMP 시스템의 클러스터들 사이에 있는 버스에서는 SCI (scalable coherent interface) 기술을 사용하여 데이터가 움직인다. SCI는 다중 클러스터의 노드에 걸쳐 캐시 일관성이라고 불리는 것과 대등하다.
 	AMP : 두 개 이상의 프로세서가 각각 자신만의 특정 기능을 수행하는 아키텍쳐. 
	  예를 들어 하나의 프로세서가 메인 운영체제를 실행하고, 다른 프로세서는 I/O 오퍼레이션 기능을 수행하는 형태.
	  이 때, 두 개의 프로세서는 메인 메모리에서 자신의 커널 이미지를 실행하고 주소 공간 역시 분리되어 있는 컨셉.
	  (커널은 동일한 커널을 사용할 수도, 다른 커널을 사용할 수도 있다)


	heterogeneous multi-core

	intel developers guide
	www.coreboot.org


o 분석 tools / knowhow
	- 특정 파일의 전처리된 파일 생성
		make mm/memory.i

	- 특정 디렉토리 (모듈) 빌드
		make SUBDIRS=drivers/block/company modules

	- 빌드시 전체 중간파일 생성
		KBUILD_CFLAGS에 -save-temps=obj 추가

	- dump 파일 생성 (d: dump, S: full contents, s: source, l:line number, x: all-headers)
		arm-linux-gnueabihf-objdump -ds vmlinux > vmlinux.txt

	- 커널 분석 후 각 디렉토리에 build시 사용된 command가 남아 있다.
		vi .vmlinux.cmd


o profiling
	DDMS
	oprofile

o ftrace
	https://www.kernel.org/doc/Documentation/trace/ftrace.txt
	https://www.kernel.org/doc/Documentation/trace/ftrace-design.txt
	http://elinux.org/Ftrace

	http://lwn.net/Articles/322666/
	http://lwn.net/Articles/365835/
	http://lwn.net/Articles/366796/
	http://lwn.net/Articles/370423/

	http://events.linuxfoundation.org/slides/2010/linuxcon_japan/linuxcon_jp2010_rostedt.pdf

	http://www.kandroid.org/board/board.php?board=conference&command=body&no=81

	- kernel internal operation tracer
	- kenrel 분석시 종종 봤던 trace 관련 함수들이 이런 분석을 위한 것이었구나
	- sys/debugfs를 사용하는 것으로 보아 runtime시에 직접 확인할 수 있는 것이었구나.

	- config의
	“Kernel hacking”
		“Tracers”

	file:///Users/freestyle/Downloads/30.kandroid-8th-debugging-ftrace-20111016-1550.pdf

o 
	http://elinux.org/Kernel_Trace_Systems



o Data Structure

	TREE - rbtree

		http://thesoul214.tistory.com/113
		http://blog.secmem.org/177

		http://ko.wikipedia.org/wiki/%EB%A0%88%EB%93%9C-%EB%B8%94%EB%9E%99_%ED%8A%B8%EB%A6%AC
		http://en.wikipedia.org/wiki/Red%E2%80%93black_tree
		http://sweeper.egloos.com/900135


	TREE - ast-tree
		http://talkingaboutme.tistory.com/514
		https://www.google.co.kr/#newwindow=1&q=ast+tree


	LIST - doubly linked list

	HLIST


o DMA
	http://elinux.org/images/4/49/20140429-dma.pdf

	DMA Engine != DMA mapping

	* architecture specific
	#include <asm/cacheflush.h>
	#include <asm/outercache.h>


	* DMA Mapping API

	linux/dma-mapping.h
	│
	├─ linux/dma-attrs.h
	├─ linux/dma-direction.h
	├─ linux/scatterlist.h
	│
	#ifdef CONFIG_HAS_DMA
	└─ asm/dma-mapping.h
	#else
	└─ asm-generic/dma-mapping-broken.h
	#endif

	linux/dma-mapping.h
	│
	├─ linux/dma-attrs.h
	├─ linux/dma-direction.h
	├─ linux/scatterlist.h
	│
	└─ arch/arm/include/asm/dma-mapping.h
	 │
	 ├─ asm-generic/dma-mapping-common.h
	 └─ asm-generic/dma-coherent.h



o dma mapping
	arch/arm/mm/dma-mapping.c
	get_dma_ops()에서 archdata가 별도로 지정되지 않았을 경우 사용됨.

	struct dma_map_ops arm_dma_ops = {
		.alloc		= arm_dma_alloc,
		.free		= arm_dma_free,
		.mmap		= arm_dma_mmap,
		…
	};

o DMA Engine Driver PL08x
	drivers/dma/amba-pl08x.c











64bit VA
	arm64:numa: Add numa support for arm64 platforms.

	percpu first chunk를 lowmem에 위치 <- 다른 node에 있어서 느리지 않냐?
	CPU수만큼 copy.
	numa는 dynamic chunk를 numa에 위치.

	39bit











********************************************
	SMP
********************************************

	o percpu

	o spinlock
		if (smp)	// spinlock_api_smp.h
			preempt_disable();
			do_raw_spin_lock();
		else		// spinlock_api_up.h
			preempt_disable();

	o smp_mb() ? dmb() : barrier()


scheduling
	o preempt_disable()
		#define preempt_disable() \
		do { \
			inc_preempt_count(); \
			barrier(); \
		} while (0)

	o preempt_count
		#define inc_preempt_count() add_preempt_count(1)
	  	# define add_preempt_count(val) do { preempt_count() += (val); } while (0)
		#define preempt_count() (current_thread_info()->preempt_count)

	o barrier()	/* compiler optimize barrier */
		#define barrier() __asm__ __volatile__("": : :"memory")

thread_info
	struct thread_info {
		. . .
		int         preempt_count;  /* 0 => preemptable, <0 => bug */
		struct task_struct  *task;      /* main task structure */
		. . .
	}

	struct task_struct {
		. . .
		void *stack;
		. . .
	}

	/* task_struct -> thread_info */
	#define task_thread_info(task)  ((struct thread_info *)(task)->stack)

	union thread_union {
		struct thread_info thread_info;
		unsigned long stack[THREAD_SIZE/sizeof(long)];
	};

	o arch/arm/include/asm/thread_info.h
	static inline struct thread_info *current_thread_info(void)
	{
		register unsigned long sp asm ("sp");
		return (struct thread_info *)(sp & ~(THREAD_SIZE - 1));
	}





********************************************
        ZONE_MOVABLE
********************************************

	* zone_movable이란? page 단편화을 처리할 수 있게 움직일 수 있는 page.
	* user page는 거의 다 movable table
	* zone_movable의 크기는?
	* NUMA…



********************************************
        SPINLOCK
********************************************

/* DEBUG 개념을 배제한 상태 */
***** include/linux/spinlock_api_smp.h

static inline void __raw_spin_lock(raw_spinlock_t *lock)
{
	preempt_disable();    /* 선점불가 */
	do_raw_spin_lock();
}


include/linux/spinlock.h

static inline void spin_lock(spinlock_t *lock)
{
	raw_spin_lock(&lock->rlock);
}

#define raw_spin_lock(lock) _raw_spin_lock(lock)


***** include/linux/spinlock_api_up.h
#define _raw_spin_lock(lock)            __LOCK(lock)



do_raw_spin_lock()
{
	arch_spin_lock
}

static inline void spin_lock_irq(spinlock_t *lock)
{
	raw_spin_lock_irq(&lock->rlock);
}

#define spin_lock_irqsave(lock, flags)              \
do {
    raw_spin_lock_irqsave(spinlock_check(lock), flags); \
} while (0)






********************************************
        completion
********************************************

kernel/sched/completion.c
	complete()
		signals a single thread waiting on this completion
	complete_all()
		signals all threads waiting on this completion

	wait_for_completion()
		waits for completion of a task
	wait_for_completion_timeout()
		waits for completion of a task (w/timeout)






********************************************
        compiler syntax
********************************************

	o <linux/compiler.h>

	o __typeof__
		expression의 type을 참조한다.

#define max(a,b) \
       ({ typeof (a) _a = (a); \
           typeof (b) _b = (b); \
         _a > _b ? _a : _b; })

http://gcc.gnu.org/onlinedocs/gcc/Typeof.html





********************************************
        per-CPU allocator
********************************************

[참고]
	o http://studyfoss.egloos.com/5375570
	o http://studyfoss.egloos.com/5377666
	o http://www.makelinux.net/ldd3/chp-8-sect-5
	o http://lwn.net/Articles/22911/

[목적]
	o CPU마다 같은 타입의 변수 사본을 두어 lock 경쟁 없이 변수에 접근한다.
	o CPU마다 별도로 존재하므로 HW Cache의 hit rate가 높아지는 효과가 있다.

[종류]
	o 왜 정적/동적이 필요할까?
	정적 - compile time에 확정된…
		kernel 자체, built-in module, reserved의 정체는?
	동적 - module, 추가 또는 확장 가능한 instance?


	#include <linux/percpu.h>

	o 정적 per-CPU 변수 선언
		DEFINE_PER_CPU(type, name)
	o 정적 per-CPU 변수 접근
		get_cpu_var(sockets_in_use)++;
		put_cpu_var(sockets_in_use);
	o 다른 cpu의 per-CPU 변수 접근
		per_cpu(variable, int cpu_id);			// 변수를 전달받아 변수를 리턴하는 인터페이스


	o 동적 per-CPU 변수 선언
		void *alloc_percpu(type);
		void *__alloc_percpu(size_t size, size_t align);
	o 동적 per-CPU 변수 해제
		free_percpu
	o 동적 per-CPU 변수 사용
		per_cpu_ptr(void *per_cpu_var, int cpu_id);	// 포인터를 전달받아 포인터를 리턴하는 인터페이스

[예제]
        o 통계 등에 사용될 때 각 CPU의 값을 합산해 보여주면 된다.
	o 각각 사용 예를 쓰면 되겠다.

[구현]
	o setup_per_cpu_area
		1. pcpu_embed_first_chunk
		2. delta = pcpu_base_addr - __per_cpu_start;
			pcpu_base_addr  : group이 bootmem으로 할당 받은 메모리 중 가장 낮은 주소
			__per_cpu_start : .data..percpu 영역의 시작 주소
		3. cpu마다 돌면서 __per_cpu_offset[cpu] = delta + pcpu_unit_offsets[cpu];
			pcpu_unit_offsets는 group base_offset에 unit 당 offset을 더한 값

	o __this_cpu_ptr
	setup_per_cpu_area에서 채운 __per_cpu_offset에서 현재의 processor id로 값을 찾아온다.


	o 동적 변수를 접근할 때 사용하는 per_cpu_ptr을 분석해 보자.

#define per_cpu_ptr(ptr, cpu)   SHIFT_PERCPU_PTR((ptr), per_cpu_offset((cpu)))

SHIFT_PERCPU_PTR(p, off)
	p + off가 리턴된다.

#define per_cpu_offset(x) (__per_cpu_offset[x])

unsigned long __per_cpu_offset[NR_CPUS] __read_mostly;
	전역변수 배열에서 x번째 멤버를 가져온다. 이 전역변수는 setup_per_cpu_area에서 초기화 되었다.

결국 특정 cpu의 unit block (각 32KB)에서 ptr의 위치가 리턴된다.






********************************************
        kmem_cache
********************************************

o kmem_cache_create
o kmem_cache_destory

o kmem_cache_open
	kmem_cache 구조체 자체 설정, kmem_cache_cpu, kmem_cache_node 할당 및 초기화
o kmem_cache_close
	kmem_cache_cpu, kmem_cache_node 해제




********************************************
        RCU (read, copy, update)
********************************************

	동기화 매커니즘(synchronization mechanism)의 하나.
	하나의 updater와 concurrent하게 reader들을 동작하도록 하여 시스템의 scalability를 향상시키는 lock free 메커니즘이다.
		* 주의 : updater들간의 동기화는 보장하지 않는다. 즉 updater간 별도의 동기화 매커니즘이 필요하다.

	주로 읽기 연산만 일어나고, 쓰기 연산은 거의 일어나지 않는 객체에 주로 쓰인다.
	Reader-Writer lock과 유사하지만, 읽기시에 block이 발생하지 않고(wait-free) 오버헤드가 극도로 작다.
	반면 쓰기 연산의 오버헤드는 크다. 쓰기에 필요한 동기화의 시간 복잡도가 RCU로 보호되는 객체의 크기에 비례해 커진다.


	기본 원리
	1. Publish-Subscribe mechanism (리더 접근. 삭제)
		; publish - rcu_assign_pointer(), subscribe - rcu_dereference()
	2. Wait For Pre-Existing RCU Readers to Complete (업데이터. 삭제)
		; destructive operation
	3. Maintain Multiple Versions of Recently Updated Objects (리더 접근.)


	example)
	rcu_read_lock(void)
	rcu_dereference()
	rcu_read_unlock(void)



	1. Publish-Subscribe mechanism (for insertion)

		Category | Publish			Retract					Subscribe

		Pointers | rcu_assign_pointer()		rcu_assign_pointer(..., NULL)		rcu_dereference()

		Lists	 | list_add_rcu()		list_del_rcu()				list_for_each_entry_rcu()	
			   list_add_tail_rcu()
			   list_replace_rcu()

		Hlists   | hlist_add_after_rcu()	hlist_del_rcu()				hlist_for_each_entry_rcu()
			   hlist_add_before_rcu()
			   hlist_add_head_rcu()
			   hlist_replace_rcu()


	2. Wait For Pre-Existing RCU Readers to Complete (for delete)

		RCU를 사용하는 가장 큰 목적은 performance degradation이나 scalability에 대한 제한,
		복잡한 deadlock problem이나 메모리 leak hazard와 같은 문제점에 대한 걱정 없이 사용할 수 있다.


		* destructive operation이 두 단계(phase)로 나뉘는 게 rcu의 핵심이다.
		removal phase : 제거될 data에 대한 새로운 참조를 막는다. 새로운 버전의 data에는 접근 가능하다.
				단 각 data에 대한 참조는 중간 상태를 허용하지 않는다.
				이것이 reader의 동시접근이 가능한 이유이다.
		reclamation phase : 이전 data에 대한 메모리 해제 단계.
				reader의 이전 data에 대한 참조가 모두 끝나기 전까지 reclamation phase는 시작되지 않는다.

		updater에 의해 removal phase는 바로 실행될 수 있는 반면,
		reclamation phase는 removal phase 동안 active 되어 있는 reader가 완료될 때까지 연기된다.
		즉, reader가 critical section을 빠져나갔음을 block 상태로 대기하거나 callback을 등록하여 알 수 있어야 한다.

		하지만 rcu_read_lock(), rcu_read_unlock()은 단지 preempt_disable()/preempt_enable()일 뿐이며
		non-PREEMPT일 경우 어떤 코드도 생성하지 않는다. 따라서 reader가 임계구역을 빠져나갔는지 알 수 있는 방법이 없다.

		대신 전통적인 rcu에서는 이 read-side 임계구역에서 sleep이나 block이 발생할 수 없다는 특징을 이용해 context switching이 발생하면
		임계구역을 벗어났다고 판단한다. 따라서 모든 cpu에서 한 번 이상 context switching이 발생했다면 read-side 임계구역이 끝났다고 할 수 있다.

		하지만 interrupt, NMI, CPU hotplug 등에 의해 실제 구현은 더 복잡하다. 또한 RT는 보다 복잡해 다른 접근을 필요로 한다.


	3. Maintain Multiple Versions of Recently Updated Objects (for readers)








	주요 API

		http://lwn.net/Articles/264090/

		The core RCU API is quite small:
		a.  rcu_read_lock()
		b.  rcu_read_unlock()
		c.  synchronize_rcu() / call_rcu()
		d.  rcu_assign_pointer()
		e.  rcu_dereference()



		1. 할당
		rcu_assign_pointer() - assign to RCU-protected pointer
			ensuring that any concurrent RCU readers will see any prior initialization.
			(새로운 structure를 publication 한다)



		rcu_read_lock()			; current의 rcu_read_lock_nesting 증가, barrier
			rcu_dereference() - publish된 값을 읽는다.
		rcu_read_unlock()

		RCU는 update와 reader들 사이에 concurrency를 향상시키는 것. update들 간에  concurrency를 보장하는 매커니즘이 아니다.


		* update-side primitives
			synchronize_rcu() - Wait For Pre-Existing RCU Readers to Complete
				PREEMPT_RCU인 경우 : call_rcu
				non-PREEMPT RCU인 경우 : synchronize_sched
			call_rcu() 
			


	용어
	srcu : sleepable RCU


	위치
	include/linux/rcupdate.h
		rcu_read_lock
		rcu_assign_pointer
	include/linux/rculist.h
		list_for_each_entry_rcu
	kernel/rcutiny.c
	kernel/rcutree.c



	[참고]
		barrios RCU
		http://www.rdrop.com/users/paulmck/RCU/whatisRCU.html
		http://summerlight.tistory.com/11


	* Grace Period
		rcu_start_gp
			rsp->gpnum++;

			rcu_for_each_node_breadth_first(rsp, rnp) {
				rnp->gpnum = rsp->gpnum;

		note_new_gpnum
			__note_new_gpnum
				rdp->gpnum = rnp->gpnum;




********************************************
        completion
********************************************

	[자료] https://www.linux.co.kr/home/lecture/index.php?cateNo=&secNo=&theNo=&leccode=11129

	task 사이의 ‘complete’ 이벤트를 보장하기 위한 동기화 매커니즘.
	‘complete’이벤트를 기다리는 task는 sleep 상태로 대기하므로 interrupt context에서 사용될 수 없다.

	completion이 먼저 호출되었다면 이미 완료되었으므로 scheduling 되지 않고 바로 리턴한다.


	struct completion completion;

	init_completion(&completion);
	wait_for_completion(&completion);

	/* kernel/sched/core.c */
	complete(&complete);		// 하나의 task만 깨운다.
	complete_all(&complete);	// 큐에 대기 중인 모든 task를 깨운다.

	See also:  complete(), wait_for_completion() (and friends _timeout,
	 _interruptible, _interruptible_timeout, and _killable), init_completion(),
	 and macros DECLARE_COMPLETION(), DECLARE_COMPLETION_ONSTACK(), and INIT_COMPLETION().





********************************************
        bitops
********************************************

	#include <linux/bitops.h>
	#include <asm/bitops.h>		/* architecture specific, linux에서 include함 */


  bit 검색
  bit 설정 / 원자적 연산
  hweight
  


	arch/arm/include/asm/bitops.h
	o set_bit류
		#define set_bit(nr,p)           ATOMIC_BITOP(set_bit,nr,p)
		#define clear_bit(nr,p)         ATOMIC_BITOP(clear_bit,nr,p)
		#define change_bit(nr,p)        ATOMIC_BITOP(change_bit,nr,p)
	o fls류
	o find류
		find_first_zero_bit -> _find_first_zero_bit_le

	o test_and_set_bit류


	arch/arm/lib/ 아래
		bitops.h          ; bitop, testop assembly macro 선언 아래 assem routine에서 include
		changebit.S       ; bitop   _change_bit, eor
		clearbit.S        ; bitop   _clear_bit, bic
		setbit.S          ; bitop   _set_bit, orr
		testchangebit.S   ; testop  _test_and_change_bit, eor, str
		testclearbit.S    ; testop  _test_and_clear_bit, bicne, strne
		testsetbit.S      ; testop  _test_and_set_bit, orreq, streq

		findbit.S
		_find_first_zero_bit_le
		_find_next_zero_bit_le
		_find_first_bit_le
		_find_next_bit_le


















********************************************
	syscall (system call)
********************************************

	arch/arm/kernel/entry-common.S
		    .equ NR_syscalls,0
		#define CALL(x) .equ NR_syscalls,NR_syscalls+1		// NR_syscalls가 CALL 선언된 수만큼 증가한 최종값으로 선언.
		#include "calls.S"

	arch/arm/kernel/calls.S
		CALL(sys_restart_syscall)
		CALL(sys_exit)
		…

	include/linux/syscalls.h - Linux syscall interfaces (non-arch-specific)
		…
		#define SYSCALL_DEFINE3(name, ...) SYSCALL_DEFINEx(3, _##name, __VA_ARGS__)

		#define SYSCALL_DEFINEx(x, sname, ...)              \
		    __SYSCALL_DEFINEx(x, sname, __VA_ARGS__)

		#define __SYSCALL_DEFINEx(x, name, ...)
		    asmlinkage long sys##name(__SC_DECL##x(__VA_ARGS__))

		asmlinkage long sys_ioctl(unsigned int fd, unsigned int cmd,
		                unsigned long arg);


	fs/ioctl.c
		#include <linux/syscalls.h>
		SYSCALL_DEFINE3(ioctl, unsigned int, fd, unsigned int, cmd, unsigned long, arg)





	* system call 선언 위치 찾기
		1) arch/arm/kernel/calls.S 에서 목록 확인
		
		2-1) System.map 에서 symbol 이름으로 찾기
		$ arm-linux-gnueabihf-addr2line —f e vmlinux 800b5c54
		sys_read
		/home/freestyle/kernel/iamroot9C/fs/read_write.c:463

		2-2 make ARCH=arm tags
		:tj sys_read

	* system call trace
		$ strace ./user_program






	* ARM Exception Vector Table (low/high)

	Exception			Entry Mode
	———————————————————————————————
	Reset				SVC
	Undefined Instruction		UNDEF
	Software Interrupt		SVC
	Prefetch Abort			ABT
	Data Abort			ABT
	Reserved			Reserved
	IRQ				IRQ
	FIQ				FIQ		


	* arch/arm/kernel/entry-armv.S
	==============================
	.LCvswi:
	    .word   vector_swi				// vector_swi의 주소

		…

	    .globl  __vectors_start
	__vectors_start:
	 ARM(   swi SYS_ERROR0  )
	 THUMB( svc #0      )
	 THUMB( nop         )
	    W(b)    vector_und + stubs_offset
	    W(ldr)  pc, .LCvswi + stubs_offset		//<- svc(=swi) 호출시 vector_swi 주소를 pc에 저장
	    W(b)    vector_pabt + stubs_offset
	    W(b)    vector_dabt + stubs_offset
	    W(b)    vector_addrexcptn + stubs_offset
	    W(b)    vector_irq + stubs_offset
	    W(b)    vector_fiq + stubs_offset
	==============================


	* arch/arm/kernel/entry-common.S
	==============================
	ENTRY(vector_swi)
	    sub sp, sp, #S_FRAME_SIZE
	    stmia   sp, {r0 - r12}          @ Calling r0 - r12
	 ARM(   add r8, sp, #S_PC       )
	 ARM(   stmdb   r8, {sp, lr}^       )   @ Calling sp, lr
	    mrs r8, spsr            @ called from non-FIQ mode, so ok.
	    str lr, [sp, #S_PC]         @ Save calling PC
	    str r8, [sp, #S_PSR]        @ Save CPSR
	    str r0, [sp, #S_OLD_R0]     @ Save OLD_R0
	    zero_fp
		…
	    adr lr, BSYM(ret_fast_syscall)  @ return address
	    ldrcc   pc, [tbl, scno, lsl #2]     @ call sys_* routine	//<- syscall 호출 후 ret_fast_syscall
	
		…

	ret_fast_syscall:
		…
	    bl  do_work_pending			//<- if (likely(thread_flags & _TIF_NEED_RESCHED)) schedule();
	==============================




	* user program에서 syscall 호출코드 찾기

	==============================
	#define _GNU_SOURCE      /* or _BSD_SOURCE or _SVID_SOURCE */
	#include <unistd.h>
	#include <sys/syscall.h> /* For SYS_xxx definitions */
	#include <sys/types.h>   /* For pid_t */

	static inline pid_t my_gettid (void)
	{
	    return (pid_t) syscall (SYS_gettid); /* or __NR_gettid */
	}
	==============================

		${CROSS_COMPILE}gcc -o ex ex.c -static
		${CROSS_COMPILE}objdump -dSlx ex | cat > ex_dump.txt

		1) glibc에 의한 system call
			__libc_do_syscall()에서  ‘svc 0’

		2) syscall에 의한 호출
			syscall()에서 ‘svc 0’
	







********************************************
        Virtual Process Memory
********************************************


	struct mm_struct	; memory management information for the process.
	struct vm_area_struct	; 















==================================================================================

        Kernel Memory Layout on ARM Linux

        Russell King <rmk@arm.linux.org.uk>
             November 17, 2005 (2.6.15)

This document describes the virtual memory layout which the Linux
kernel uses for ARM processors.  It indicates which regions are
free for platforms to use, and which are used by generic code.

The ARM CPU is capable of addressing a maximum of 4GB virtual memory
space, and this must be shared between user space processes, the
kernel, and hardware devices.

As the ARM architecture matures, it becomes necessary to reserve
certain regions of VM space for use for new facilities; therefore
this document may reserve more VM space over time.

Start       End     Use
--------------------------------------------------------------------------
ffff8000    ffffffff    copy_user_page / clear_user_page use.
                For SA11xx and Xscale, this is used to
                setup a minicache mapping.

ffff4000    ffffffff    cache aliasing on ARMv6 and later CPUs.

ffff1000    ffff7fff    Reserved.
                Platforms must not use this address range.

ffff0000    ffff0fff    CPU vector page.
                The CPU vectors are mapped here if the
                CPU supports vector relocation (control
                register V bit.)

fffe0000    fffeffff    XScale cache flush area.  This is used
                in proc-xscale.S to flush the whole data
                cache. (XScale does not have TCM.)

fffe8000    fffeffff    DTCM mapping area for platforms with
                DTCM mounted inside the CPU.

fffe0000    fffe7fff    ITCM mapping area for platforms with
                ITCM mounted inside the CPU.

fff00000    fffdffff    Fixmap mapping region.  Addresses provided
                by fix_to_virt() will be located here.

ffc00000    ffefffff    DMA memory mapping region.  Memory returned
                by the dma_alloc_xxx functions will be
                dynamically mapped here.

ff000000    ffbfffff    Reserved for future expansion of DMA
                mapping region.

VMALLOC_START   VMALLOC_END-1   vmalloc() / ioremap() space.
                Memory returned by vmalloc/ioremap will
                be dynamically placed in this region.
                Machine specific static mappings are also
                located here through iotable_init().
                VMALLOC_START is based upon the value
                of the high_memory variable, and VMALLOC_END
                is equal to 0xff000000.

PAGE_OFFSET high_memory-1   Kernel direct-mapped RAM region.
                This maps the platforms RAM, and typically
                maps all platform RAM in a 1:1 relationship.

PKMAP_BASE  PAGE_OFFSET-1   Permanent kernel mappings
                One way of mapping HIGHMEM pages into kernel
                space.

MODULES_VADDR   MODULES_END-1   Kernel module space
                Kernel modules inserted via insmod are
                placed here using dynamic mappings.

00001000    TASK_SIZE-1 User space mappings
                Per-thread mappings are placed here via
                the mmap() system call.

00000000    00000fff    CPU vector page / null pointer trap
                CPUs which do not support vector remapping
                place their vector page here.  NULL pointer
                dereferences by both the kernel and user
                space are also caught via this mapping.

Please note that mappings which collide with the above areas may result
in a non-bootable kernel, or may cause the kernel to (eventually) panic
at run time.

Since future CPUs may impact the kernel mapping layout, user programs
must not access any memory which is not mapped inside their 0x0001000
to TASK_SIZE address range.  If they wish to access these areas, they
must set up their own mappings using open() and mmap().

==================================================================================









* 공부할 목록

Task
	- 태스크 생성, 실행, 상태 전이
	- scheduling ; 커널이 시스템에 존재하는 여러 개의 실행 가능 thread 중 cpu라는 자원을 어느 thread에게 할당할 것인가 결정하는 알고리즘
		O(1)
		CFS
	- signal
	- ipc

Memory
	- 물리 메모리 관리
		slab/slob/slub
		buddy allocator (lazy buddy)
	- 가상 메모리 관리
		vmalloc
		vmap
	- segmentation / paging
	- page fault
	- page cache

	- kmem_cache_create, kmem_cache_alloc, kmem_cache_free, kmem_cache_destroy
		/proc/slabinfo
		struct kmem_cache
	- 동작 메모리 할당(kmalloc, vmalloc, __get_page_size?)과 회수시, 메모리 부족시에 어떻게 동작하는가?

FS
	- file management
	- access control
	- inode 관리
	- directory 관리
	- super block 관리

Network
	- socket interface
	- tcp/ip protocol

Device Driver
	- driver

Kernel Mechanism
	- critical section / locking
		spinlock
		semaphore
		mutex
		rwlock : reader와 writer가 다른 lock 조건을 사용. writer가 lock을 잡은동안 다른 writer나 reader는 접근할 수 없고, reader와 reader의 중첩된 lock은 허용된다.
			단, writer 역시 reader가 lock을 잡은동안 대기해야 하므로 writer가 굶주리는 문제가 발생할 수 있다.
			구현은 include/linux/rwlock.h.
			writer는 lock이 0이어야 접근 가능, 즉, writer나 reader가 lock을 보유하고 있다면 접근할 수 없다. 접근 후 0x80000000(음수 최대값)으로 설정함.
			reader는 lock이 양수여야 접근 가능. 즉, writer가 lock을 보유하고 있다면 접근 할 수 없다. reader사이에는 lock이 중첩될 수 있다. 접근 후 lock+1.
		rcu
		percpu
	- cgroup
	- userspace <-> kernel communication (syscall)
		ioctl
		netlink socket
	- sysfs/debugfs

Architecture Specific
	- SMP
	- atomic operation
	- interrupt
	- MMU/TLB (pagetable)


Other thing
	- scripts/***
	- tools/perf


	o function call trace
		kernel/list.txt에 정리
		Ftrace
	o UML로 call routine 정리
————————————————————————————————————————————————————————————————————————————————————————————————————————————————
































program counter, instruction counter and location counter are same and it is a type of register which holds the location of current program being executed by holding its address and the contents of the program counter is transferred to the control unit basing on the MDR (Memory Data Register)instruction.

And the location counter transfer the control to the MAR(memory Address Register) , now it also contains the address of the current executed memory location and now MBR(memory buffer register) contains a copy of the content of memory which is specified by MAR.

label이 바이너리 상태일 때는 location counter에 따른 상대주소이지만, 메모리에 올라가면 MAR와 더해 실제 주소로 변경된다.


pc-related 방식의 장점은 무엇인가?











시작
Makefile, lds를 봐야한다.
  vexpress build시 어떤 파일을 볼지 (부트로더가 compressed 를 어디에 올리나?)



VMSA <- arm arm 1602
ID_MMFR0
r11  <- MMFR0값
Ctrl + W ]

MMU 켤 때는 Cache부터 켜놓고, MMU Enable
r3 0x60004000

ARM VMSA B3-17 p.1457
Table 형태 B3-41 Table. P.1466

Cortex A Programming Guide
Page Table Entry Format

Page Directory와 Page Table

ARM ARM P.1541
Domain 설정

adr의 사용이유 : pc + label(상대주소) -> 절대주소

piggy.gzip <- Image 압축한 것













arch/arm/boot/compressed/head.S
115 line부터

  * info as로 directive 검색이 가능하다

as 문서 directive
.type


arch/arm/kernel/head.S



.align <- arm에서는 2 ** n
http://www.spinics.net/lists/arm-kernel/msg11567.html
[from as manual] The way the required alignment is specified varies from system to system.

http://sourceware.org/binutils/docs/as/ARM-Directives.html
.align expression [, expression]
This is the generic .align directive. For the ARM however if the first argument is zero (ie no alignment is needed) the assembler will behave as if the argument had been 2 (ie pad to the next four byte boundary). This is for compatibility with ARM's own assembler.



20120915
1420라인부터.
왜 flush를 하는데 왜 cache line의 크기, index 사이즈 이런 것을 직접 구해와서 명령을 내리는 구조일까?

CP15DSB <- full system 0
DSB <- 인스트럭션이 추가되었다.
  This option is referred to as the full system DSB



GOT?
아직도 relocate되었다는 것의 의미가 이해 안 간다.


.word LC0    <- 어셈블 타임에 값이 들어가는 것 아닌가? 링커가 나중에 수정해 주지 않고.
내 생각은 간단하다.
overlap시 해준 relocate 말하는 게 아닐까.

restart:    adr r0, LC0   (LC0의 주소를 r0에 load. adr은 assemble time에 처리되는 의사 명령어)
  -> add r0, pc, #offset      <- 실행시에 pc가 location counter 값과 달리 메모리 location 값?

단서
If delta is zero, we are running at the address we were linked at.

restart: adr r0, LC0     <- r0에는 pc + offset이 들어가고, 
	ldmia   r0, {r1, r2, r3, r6, r10, r11, r12}   ; r1에는 .word LC0가 들어간다.
	sub r0, r0, r1    ; 당연히 r0-r1이 다를 수 밖에 없지 않는 것인가.





20120922

KERNEL_RAM_VADDR

swapper_pg_dir
  초기 페이지 테이블의 가상 주소
  page tables 16K below KERNEL_RAM_VADDR


inline assembly
  http://wiki.kldp.org/KoreanDoc/html/EmbeddedKernel-KLDP/app3.basic.html

.macro <- assembly output을 생성한다. 이름 다음에 오는 것들은 argument.

Processor ID는 
__lookup_processor_type


mrc p15, 0, r9, c0, c0      @ get processor id
bl  __lookup_processor_type     @ r5=procinfo r9=cpuid
  .proc.info.init <- arch/arm/mm/proc-v7.S에 정의된  .section

procinfo 구조체 선언은 asm/procinfo.h에 있다고 한다.
.long .
.long __proc_info_begin    <- 어셈블시에 사용되는 이 주소들은 다 VA?

vmlinux.lds를 보면 __proc_info_begin = .; *(.proc.info.init) __proc_info_end = .;
.proc.info.init은 arch/arm/mm/proc-v7.S에 있다.
  __v7_ca9mp_proc_info: <-  cortex-a9 mp




구조체
arch/arm/mm/cache-v7.S


__initdata
http://blog.naver.com/PostView.nhn?blogId=wjdguddnr00&logNo=20018010170&parentCategoryNo=9&viewDate=&currentPage=1&listtype=0




arch/arm/Makefile TEXT_OFFSET := $(textofs-y) 

PAGE_OFFSET [VA]     0x8000 0000
TEXT_OFFSET [offset] (make 시에 0x00008000)

adr로 label 주소를 load 하면 물리주소?
. , label 기본적으로 VA


mum disable일 때 VA가 그대로 PA 접근이 되는 거겠지?
  if the MMU is disabled, they use the flat address mapping, and all mappings are considered global.
label 값들은 기본적으로 offset이겠지?
mum disable일 때 pc 값은 VA? PA?


http://www.iamroot.org/xe/61099#comment_61348

head.S
r5 : procinfo
r9 : get processor id
r8 : PAGE_OFFSET(virtual => physical)


arch/arm/include/asm/memory.h
__pv_stub
__virt_to_phys
__phys_to_virt

vmlinux.lds
.init.pv_table : {
 __pv_table_begin = .;
 *(.pv_table)
 __pv_table_end = .;
}

상위 8비트 (하위 24비트는 왜 align?)
__PV_BITS_31_24 0x81000000
0x80008000 <- 커널 시작
r8은 PA로 변환한 PAGE_OFFSET 주소가 들어 있음
str r8, [r7]    @ save computed PHYS_OFFSET to __pv_phys_offset

    __HEAD           <- .section    ".head.text","ax"
__fixup_pv_table:
    adr r0, 1f
    ldmia   r0, {r3-r5, r7}                                                                                                                                   
    sub r3, r0, r3  @ PHYS_OFFSET - PAGE_OFFSET    ; r4,r5,r7를 PA로 변환
    add r4, r4, r3  @ adjust table start address   ; r8에는 위에서 PA로 변환한 PAGE_OFFSET 
    add r5, r5, r3  @ adjust table end address 
    add r7, r7, r3  @ adjust __pv_phys_offset address  ; r3는 PA-VA ; VA에다 때려주면 PA
    str r8, [r7]    @ save computed PHYS_OFFSET to __pv_phys_offset
    mov r6, r3, lsr #24 @ constant for add/sub instructions ; r6는 (PA-VA)의 상위 8비트
    teq r3, r6, lsl #24 @ must be 16MiB aligned
THUMB(  it  ne      @ cross section branch )
    bne __error 
    str r6, [r7, #4]    @ save to __pv_offset ; __pv_phys_offset + 4 에 r6 저장
    b   __fixup_a_pv_table
ENDPROC(__fixup_pv_table)

    .align  
1:  .long   .                 @r3
    .long   __pv_table_begin  @r4
    .long   __pv_table_end    @r5
2:  .long   __pv_phys_offset  @r7

    .text   



    .data   
    .globl  __pv_phys_offset
    .type   __pv_phys_offset, %object                                                                                                                         
__pv_phys_offset:
    .long   0
    .size   __pv_phys_offset, . - __pv_phys_offset
__pv_offset:
    .long   0

#define __pa(x)         __virt_to_phys((unsigned long)(x))


pv_table 왜 쓰는가?
무엇이 저장되나? 


ldrcc   r7, [r4], #4  
r3는 PA-VA


    b   2f                                                                                                                                                    
1:  ldr ip, [r7, r3]        ; 가져온 add/sub instruction 주소(VA)를 PA로 변환해 값을 가져옴
    bic ip, ip, #0x000000ff ; 하위 8비트를 날림
    orr ip, ip, r6  @ mask in offset bits 31-24
                            ; r6는 (PA-VA)의 상위 8비트. instruction을 변경함
    str ip, [r7, r3]
2:  cmp r4, r5
    ldrcc   r7, [r4], #4    @ use branch for delay slot
                            ; r4 __pv_table_begin의 entry값을 r7에 저장 (r7은 VA)
    bcc 1b  
    mov pc, lr



pv_table 용처는? 왜 이걸 다 바꿔두지?

PHYS_OFFSET vmlinux.lds.S 0x80000000
PAGE_OFFSET 0x80000000



arch/arm/include/asm/page.h
    147 #ifdef CONFIG_ARM_LPAE
    148 #include <asm/pgtable-3level-types.h>
    149 #else
    150 #include <asm/pgtable-2level-types.h>
    151 #endif


MMU table entry
cortex a series pg



























config ARM_PATCH_PHYS_VIRT
    bool "Patch physical to virtual translations at runtime" if EMBEDDED
    default y
    depends on !XIP_KERNEL && MMU
    depends on !ARCH_REALVIEW || !SPARSEMEM
    help 
      Patch phys-to-virt and virt-to-phys translation functions at
      boot and module load time according to the position of the
      kernel in system memory.

      This can only be used with non-XIP MMU kernels where the base 
      of physical memory is at a 16MB boundary.

      Only disable this option if you know that you do not require
      this feature (eg, building a kernel for a single machine) and
      you need to shrink the kernel to the minimal size.


부트 타임, 모듈 로드 타임일 때 PV->VA, VA->PA를 patch하는 코드. (여기서 patch가 무슨 의미일까?)
커널의 시스템 메로리상의 위치를 기준으로 하기 때문에, XIP 커널에서는 사용할 수 없고, VA<->PA 변환이기에 MMU를 사용하는 시스템에서 사용한다.

퍼포먼스를 위해 이미지 사이즈가 더 늘어나더라도 이 작업(어떤?)을 수행한다.
where the base of physical memory is at a 16MB boundary.
16MB로 정렬되어야 하는 이유 -> 0xAABBBBBB 0xAA만 사용하기 때문에

런타임에 PA<->VA를 바꾼다. 변환 형식은 다음과 같다.
    PA = VA + ([PA]PHYS_OFFSET - [VA]PAGE_OFFSET)
    VA = PA - ([PA]PHYS_OFFSET - [VA]PAGE_OFFSET)


MMU 초기화에 앞서 런타임에 ([PA]PHYS_OFFSET - [VA]PAGE_OFFSET) 계산.
그러니까 MMU가 초기화 되기 전

패치내용
http://www.mail-archive.com/linux-omap@vger.kernel.org/msg42598.html

Subject: [RFC 4/5] ARM: P2V: introduce phys_to_virt/virt_to_phys runtime
        patching

This idea came from Nicolas, Eric Miao produced an initial version,
which was then rewritten into this.

Patch the physical to virtual translations at runtime.  As we modify
the code, this makes it incompatible with XIP kernels, but on allows
is to achieve this with minimal loss of performance.

As many translations are of the form:

        physical = virtual + (PHYS_OFFSET - PAGE_OFFSET)
        virtual = physical - (PHYS_OFFSET - PAGE_OFFSET)

we generate an 'add' instruction for __virt_to_phys(), and a 'sub'
instruction for __phys_to_virt().  We calculate at run time (PHYS_OFFSET
- PAGE_OFFSET) by comparing the address prior to MMU initialization with
where it should be once the MMU has been initialized, and place this
constant into the above add/sub instructions.

Once we have (PHYS_OFFSET - PAGE_OFFSET), we can calcuate the real
PHYS_OFFSET as PAGE_OFFSET is a build-time constant, and save this for
the C-mode PHYS_OFFSET variable definition to use.

At present, we are unable to support Realview with Sparsemem enabled
as this uses a complex mapping function, and MSM as this requires a
constant which will not fit in our math instruction.

Signed-off-by: Russell King <rmk+ker...@arm.linux.org.uk>





.과 add 1f는 label의 physical address를 구하기 위함.
[r7] (__pv_phys_offset)에 저장한 것은 [PA]PHYS_OFFSET
[r7, #4] (__pv_offset)에 저장한 것은 (PHYS_OFFSET - PAGE_OFFSET)상위 한 바이트

    str r8, [r7]        @ save computed PHYS_OFFSET to __pv_phys_offset
    mov r6, r3, lsr #24 @ constant for add/sub instructions @ r6에 (PHYS_OFFSET - PAGE_OFFSET) 상위 한 바이트
    teq r3, r6, lsl #24 @ must be 16MiB aligned
    bne __error
    str r6, [r7, #4]    @ save to __pv_offset
    b   __fixup_a_pv_table


1:  .long   .                  @ r3로 가져와서 adr (1f [PA] - . [VA])를 구해 r3에 저장
    .long   __pv_table_begin   @ r4로 가져와서 PA로 변환
    .long   __pv_table_end     @ r5로 가져와서 PA로 변환
2:  .long   __pv_phys_offset   @ r7로 가져와서 PA로 변환

...

    .align
2:  .long   __pv_phys_offset

    .data
    .globl  __pv_phys_offset
    .type   __pv_phys_offset, %object
__pv_phys_offset:                                                                                                                                             
    .long   0   
    .size   __pv_phys_offset, . - __pv_phys_offset
__pv_offset:
    .long   0




1:  ldr ip, [r7, r3]        @ r7은 pv_table의 값, r3는 PA-VA. pv_table의 내용은 VA이므로 PA로 변환해 실제 위치를 구해 ip로 데이터(add/sub instruction)를 가져옴
    bic ip, ip, #0x000000ff @ 마지막 한 바이트 클리어 (instruction의 encoding 참고)
    orr ip, ip, r6          @ mask in offset bits 31-24 @ 구해둔 offset의 첫 바이트를 저장
                            @   (명령내용이 __virt_to_phys, __phys_to_virt 이므로)
    str ip, [r7, r3]        @ 변경한 데이터를 다시 저장
2:  cmp r4, r5              @ __pv_table_begin ~ __pv_table_end 사이 수행
    ldrcc   r7, [r4], #4    @ use branch for delay slot @ "branch delay slot"???
    bcc 1b                  @   r4 (pv_table)에 저장된 값, .long 1b 즉 instruction의 주소를 가져옴






20121020
r5 variant
r6 revision -> variant|revision
4비트부터 12개의 비트를 추출
ubfx    r0, r0, #4, #12         @ primary part number

cortex-a9 TRM을 보면 processor id reset value 등이 나온다.

errata
  arch/arm/mach-vexpress/Kconfig에서 설정


.alt.smp.init


arch/arm/kernel/vmllinux.lds.S
#ifdef CONFIG_SMP_ON_UP
    .init.smpalt : {
        __smpalt_begin = .;                                                                                                                                     
        *(.alt.smp.init)
        __smpalt_end = .;
    }
#endif


head.S에서 테이블을 싹 갈아엎네
__fixup_smp_on_up:

ALT_SMP()
ALT_UP()


  __create_page_tables
/** arch/arm/mm/proc-v7.S
        __v7_proc __v7_ca9mp_setup
**/
ARM(   add pc, r10, #PROCINFO_INITFUNC ) 로
  mm/proc-v7.S 파일의
__v7_setup: …

architecture별 setup 실행. 아키텍처 버그 픽스도 여기서 하네.


mm/proc-v7-2level.S
.macro  v7_ttb_setup, zero, ttbr0, ttbr1, tmp

Cortex-A Series Programmer's Guide 10. MMU
  Translation Table.. 참고

TTBRx, TTBCR
TTBR0 - 
TTBR1 - 
TTBCR: Translation Table Base Control Register

page walk
  TLB miss -> page walk 할지 translate fault로 할지.





v7_ttb_setup r10, r4, r8, r5        @ TTBCR, TTBRx setup

r10 => zero
r4 => ttbr0 ; ttbr0 kernel. 바뀌지 않는 값
r8 => ttbr1 ; ttbr1 Application
r5 => tmp

/* PTWs cacheable, inner WBWA shareable, outer WBWA not shareable */
#define TTB_FLAGS_SMP   TTB_IRGN_WBWA|TTB_S|TTB_NOS|TTB_RGN_OC_WBWA
                        ((0 << 0) | (1 << 6))
                        (1 << 1)
                        (1 << 5)
                        (1 << 3)
#define PMD_FLAGS_SMP   PMD_SECT_WBWA|PMD_SECT_S



#ifdef CONFIG_MMU
    mcr p15, 0, r10, c8, c7, 0      @ invalidate I + D TLBs
    v7_ttb_setup r10, r4, r8, r5        @ TTBCR, TTBRx setup
    ldr r5, =PRRR           @ PRRR ; 0x034
    ldr r6, =NMRR           @ NMRR ; 0x038
    mcr p15, 0, r5, c10, c2, 0      @ write PRRR
    mcr p15, 0, r6, c10, c2, 1      @ write NMRR
#endif
    /*
     * Macro for setting up the TTBRx and TTBCR registers.
     * - \ttb0 and \ttb1 updated with the corresponding flags.
     */
    .macro  v7_ttb_setup, zero, ttbr0, ttbr1, tmp 
    mcr p15, 0, \zero, c2, c0, 2    @ TTB control register
    orr \ttbr0, \ttbr0, #TTB_FLAGS_SMP
    orr \ttbr1, \ttbr1, #TTB_FLAGS_SMP
    mcr p15, 0, \ttbr1, c2, c0, 1   @ load TTB1
    .endm

cache...
inner region
outer region

RPPP
NMRR

external coherency management

ThumbEE <- Architecture 몇 부터 추가되었나?
mrc p15, 0, r0, c0, c1, 0

ThumbEE register summary
ARM p.94



r5, r6
clear=0x0120c302, mmuset=0x10c03c7d,
r0에 control register를 읽어, 위 값을 초기화, 세팅 해주고 리턴 (리턴하고 어디서 쓰이나)

SCTLR.TRE ARM p.1688


Security Extensions
  ARM p.1154



__LINUX_ARM_ARCH__는

arch/arm/Makefile
arch-$(CONFIG_CPU_32v7)     :=-D__LINUX_ARM_ARCH__=7 $(call cc-option,-march=armv7-a,-march=armv5t -Wa$(comma)-march=armv7-a)


리눅스 커널은 CPU_USE_DOMAINS를 안 쓴다. AP로만…
TEX도 안 쓴다고?

__enable_mmu에서
mcr p15, 0, r4, c2, c0, 0       @ load page table pointer (TTBR0)
  (r4는 [PA] page table pointer)


mmu 켜기 전에 mov r0, r0, isb 이런 것을 때려주는 이유는?
  guideline 문서는?






head-common.S
__mmap_switched:
mmu를 켠 상태에서 진행됨

__data_loc, _sdata, __bss_start






http://sourceware.org/binutils/docs/ld/
http://korea.gnu.org/manual/release/ld/ld-sjp/ld-ko_3.html (번역)
http://korea.gnu.org/manual/release/ld/ld-mahajjh/ld_3.html (번역)

http://wiki.kldp.org/wiki.php/XIPOverview


AT ( ldadr ) - ld manual
AT 키워드 뒤에 따라 오는 표현식 ldadr는 그 섹션의 로드 주소를 지정한다. 디폴트(AT 키워드를 사용하지 않는다면)는 위치 재지정 주소와 동일하다. 이 기능은 ROM 이미지를 빌드하기 쉽도록 고안된 것이다. 예를 들어서 이 SECTIONS 정의는 두가지 출력 섹션들을 생성한다: 하나는 `.text'라고 불리는 것이며 이것은 0x1000에서 시작한다. 그리고 다른 하나는 `.mdata'라고 불리는 것이며 이것의 위치 재지정 주소가 0x2000일지라도 `.text' 섹션의 끝에 로드된다. 심벌 _data은 code{0x2000} 값으로 정의된다:


CONFIG_SMP에서는 ALT_SMP, ALT_UP 모두 쓰임
ALT_SMP    <- SMP 커널이 SMP에서 돌아갈 때?
ALT_UP     <- SMP 커널이 UP에서 돌아갈 때?



r4 Save processor ID
r5 Save machine type
r6 Save atags pointer
r7 cr_alignment:, cr_no_alignment:

start_kernel 호출시 전달하는 argument




ALIGN () - ld manual



kernel build system - .cmd 파일 용도는???
vmlinux.lds.S, vmlinux.lds.h -> vmlinux.lds



:set incsearch


__turn_mmu_on과 커널 영역에 대한 entry 생성은 동일하지 않나?
확인해 보자.




2012.11.03

http://gcc.gnu.org/onlinedocs/gcc/Function-Attributes.html
http://www.iamroot.org/xe/7111

__init
  (init할 때만 필요. init이 끝난 뒤에는 memory에서 해제)

#define __init      __section(.init.text) __cold notrace
  (init section의 해제시점은?)

likely(), unlikely() <- 내부적으로 어떻게 동작?

__cold 콜드로 따로 뺐으니 사이즈가 줄어든 거겠지?
paths leading???

가장 가까운 #ifdef, #else로 자동으로 이동할 방법 없나?

asmlinkage void __init start_kernel(void)

void __init __weak smp_setup_processor_id(void)
  껍데기만 만들어 놓고, 구현된 architecture 에서는 실제 implement 한 내용이 호출된다.

is_smp
  !!smp_on_up <- boolean으로 넘기기 위해..

c에서 extern으로 smp_on_up ??

smp_setup_processor_id
  cpu_logical_map 번호를 지정함

MPIDR ;  Multiprocessor affinity register <- TRM 문서를 봐야함.
  (cluster의 개념은?)


cgroup
http://studyfoss.egloos.com/5505982
http://studyfoss.egloos.com/5506102
http://www.kernel.org/doc/Documentation/cgroups/cgroups.txt

cgroup이 파일시스템 기능을 이용해 동적으로 처리된다고? 그럼 커널 내에서는?
  커널 외부에서는 어떤 용도로?

cgroup_init_early

커널의 동기화
atomic_t
  atomic_set(&atomic, 1);
  atomic_add   <- ldrex, strex로 구현.


open access
exclusive access

2개 일 때
ldrex
          ldrex
          strex
strex             <- 실패. 성공

http://www.iamroot.org/xe/66152
  <- 3개일 때 Thread1의 strex가 성공해 버리는 문제가 있다.
http://en.wikipedia.org/wiki/Load-link/store-conditional
http://infocenter.arm.com/help/index.jsp?topic=/com.arm.doc.dui0204ik/Cihbghef.html

local monitor
  

TRM 6.2 TLB Organization
  Micro TLB, Main TLB

ldrex, strex 한 쌍으로 이뤄져야 한다.
  strex가 다른 쌍 안에 들어오면 실패하고 1을 리턴
  1이 리턴되었다면 ldrex부터 다시 시도 <- 이래야 자신의 ldrex, strex 사이의 원자적 수행을 보장함

ARMv6K부터 추가된 원자적 연산.
spinlock, semaphore도 내부적으로 이 명령을 사용해 구현됨

문맥전환이 되어 같은 메모리에 대해 ldrex, strex가 이뤄지는 경우


clrex가 필요한 이유 -> 실패로 만들어야 새로 읽는다.

global exclusive monitor … 멀티 thread.



A3.4.1 Exclusive access instructions and Non-shareable memory regions


Load-link/store-conditional
Micro TLB, Main TLB <- cortex-a9에서는 두 개를 나누네?



2012.11.10
inline assembly
clobber list가 뭐냐?

o <- offset화 가능한 address이다. 이런 constraint를 왜 주는 거지? 다 접근 가능한 게 아닌가?



 94     __asm__ __volatile__("@ atomic_add\n"
 95 "1: ldrex   %0, [%3]\n"
 96 "   add %0, %0, %4\n"
 97 "   strex   %1, %0, [%3]\n"
 98 "   teq %1, #0\n"
 99 "   bne 1b"
100     : "=&r" (result), "=&r" (tmp), "+Qo" (v->counter)
101     : "r" (&v->counter), "Ir" (i)
102     : "cc");

   ldrex result, &v->counter       <- result
   add result, result, i
   strex tmp, result, &v->counter  <- tmp
   teq tmp, #0
   bne 1b


cgroups
  task (분류별)묶음. subsystems에 파라미터의 셋으로 태스크 셋을 전달한다.

subsystem: 태스크의 그룹으로 특정 기능을 하는 모듈. 보통 리소스 컨트롤러. per-cgroup 제한을 둔다거나.

http://www.kernel.org/doc/Documentation/cgroups/cgroups.txt
http://studyfoss.egloos.com/5505982
http://studyfoss.egloos.com/5506102

cgroup

/* Per-subsystem/per-cgroup state maintained by the system. */
struct cgroup_subsys_state
  struct cgroup *cgroup;   /* 이 subsystem이 붙은 cgroup (뭔 소리야? 서브시스템이 cgroup에 붙나?) */

init_task <- EXPORT_SYMBOL

css_set과 cgroups의 관계는? 왜 init_css_set_link로 관리를 하나?




2012.11.10
----------
init task에 대해 봤음

__read_mostly
#define __read_mostly __attribute__((__section__(".data..read_mostly")))


2012.11.17
----------

cgroup 중국 그림
http://linux.chinaunix.net/techdoc/net/2008/12/23/1054425.shtml

김남형 블로그
http://studyfoss.egloos.com/5505982
http://studyfoss.egloos.com/5506102



cgroup : 프로세스를 그룹으로 묶어준 클래스
  cgroup의 hierarchy의 의미는?

  cgroup(rootnode 내)의 css_sets 리스트에 init_css_set_link.cgrp_link_list를 추가한다.
    왜? 언제 쓰려고?
  init_css_set의 cg_links 리스트에 init_css_set_link.cg_link_list를 추가한다.
    왜? 언제 쓰려고?
    css_set으로부터 참조되는 cgroups

css_set : 프로세스가 속한 cgroup에 설정된 서브시스템의 설정 정보(cgroup_subsys_state)를 모아 놓은 것

cg_cgroup_link - 존재 이유는? css_set과 cgroup(s)을 연결시켜 준다.

cgroup_subsys

cgroup_subsys_state

cgroupfs_root (&rootnode) 안에 cgroup이 top_cgroup이 포함되어 있다.


cftsets가 뭐지?

/* init base cftset */
cgroup_init_cftsets(ss);
  if (ss->base_cftypes) {
      ss->base_cftset.cfts = ss->base_cftypes;
      list_add_tail(&ss->base_cftset.node, &ss->cftsets);
  }

cgroup_init_cftsets(&cgroup_subsys)

  * base_cftset(struct cftype_set




 is embedded in subsys itself
    ss->base_cftset.cfts = ss->base_cftypes
    /*
      
      struct cgroup_subsys cpuset_subsys = {
        .base_cftypes = files;    /* struct cftype files. */
      };
    */

각 cgroup_subsys->   cftsets    /* list of cftype_sets (struct list_head) */
  struct cftype    *base_cftypes;
  struct cftype_set base_cftset;


  struct cftype_set
    struct list_head node   /* chained at subsys->cftsets */
    struct cftype *cfts

cpu_subsys
  ss->base_cftypes  ; cpuset.c에 cftype에 대한 포인터




cgroup_init_early

cgroup_init


rootnode는 어떤 subsystem에서도 사용되지 않는 cgroup들을 위한 계층구조
#define dummytop (&rootnode.top_cgroup)



몇 가지 자료구조를 중심으로 살펴봐야 한다.
 1. static init_css_set init_css_set;
    cgroup_init_early()에서 가장 먼저 초기화 된다.
    주석을 보면, init과 그 자식에 의해 사용되며 어떤 '계층구조(hierarchies)'가 마운트 되기 전에 선행되어야 한다고 한다.
    각 서브시스템을 위한 root state에 대한 포인터를 포함하고 있다. 또한 css_sets라는 리스트로의 중계자로 사용된다.
     
 2. static struct cgroupfs_root rootnode;
    주석을 보면, rootnode는 "dummy hierarchy"이다. unattached된 subsystem을 위해 예약되어 있다.
    이것은 단일 cgroup만 포함하고 있다. 모든 태스크들은 그 cgroup에 포함된다.
    -> unattached의 의미는?

    struct cgroupfs_root는 



struct str {};    // 비어 있는 구조체 선언
struct str x;     // 변수 선언 가능하다





2012.11.24
----------

cgrp->subsys[ss->subsys_id]


work_queue에 fn을 등록시키는듯
INIT_WORK(&css->dput_work, css_dput_fn);

process 관점 - cgroup - css_set - subsys

task와 css_set의 관계는? 언제 css_set이 새로 만들어지나?

cache line bouncing
http://barriosstory.blogspot.kr/2008/03/cache.html


tick

__CHECKER__ <- sparse 정적분석툴

arch_spin_lock
  ldrex / strex (LL/SC 명령)




local_irq_save(flags)    <- local cpu의 irq 상태를 저장하고 interrupt disable
local_irq_restore(flags)

arch_local_irq_save()
  cpsid





2012.12.01
----------
#define arch_spin_lock_flags(lock, flags) arch_spin_lock(lock)

wfe() <- 무한대기?


/*
 * Prevent the compiler from merging or refetching accesses.  The compiler
 * is also forbidden from reordering successive instances of ACCESS_ONCE(),
 * but only when the compiler is aware of some particular ordering.  One way
 * to make the compiler aware of ordering is to put the two invocations of
 * ACCESS_ONCE() in different C statements.
 *
 * This macro does absolutely -nothing- to prevent the CPU from reordering,
 * merging, or refetching absolutely anything at any time.  Its main intended
 * use is to mediate communication between process-level code and irq/NMI
 * handlers, all running on the same CPU.
 */
#define ACCESS_ONCE(x) (*(volatile typeof(x) *)&(x))


lockval.tickets.next != lockval.tickets.owner


__ARMEB__ <- Big endian일 때



wfe / sev <- instruction 쌍 Spinlock에서 사용. wait for event / signal
cortex-a9 mpcore TRM
2.5 Event communication with an external agent using WFE/SEV
A peripheral connected on the coherency port or any other external agent can participate in the WFE/SEV event communication of the Cortex-A9 MPCore processor by using the EVENTI pin.

When this pin is asserted, it sends an event message to all the Cortex-A9 processors in the cluster. This is similar to executing a SEV instruction on one processor of the cluster. This enables the external agent to signal to the processors that it has released a semaphore and that the processors can leave the power saving mode. The EVENTI input pin must remain high at least one CPUCLK clock cycle to be visible by the processors.

The external agent can see that at least one of the Cortex-A9 processors in the cluster has executed an SEV instruction by checking the EVENTO pin. This pin is set high for one CLK clock cycle when any of the Cortex-A9 processor in the cluster executes an SEV instruction.










Notifier Chain : 별도 섹션으로 이동.





__builtin_return_address(0)

자신이 속한 #ifdef, #ifndef 시작문으로 가는 방법은?




2012.12.08
----------
clockevent_chain은 static으로 파일스코프를 가진다. tick_notifier를 등록.
  raw_notifier_chain_register 실제로 등록해주는 함수는 몇 군데서 호출해주네.

raw_smp_processor_id 에서 따라오는 것...
static inline struct thread_info *current_thread_info(void) __attribute_const__;

  __attribute__((__const__))


register unsigned long sp asm ("sp");
http://gcc.gnu.org/onlinedocs/gcc-4.1.2/gcc/Global-Reg-Vars.html





struct task_struct init_task = INIT_TASK(init_task); <- 그동안 얘를 신경 쓰지 않고 넘어갔네?
union thread_union init_thread_union __init_task_data =                                                                                                                         
    { INIT_THREAD_INFO(init_task) };

#define __init_task_data __attribute__((__section__(".data..init_task"))) <- 이 섹션 이름은?


#define INIT_TASK(tsk)  \
. . .
    .stack      = &init_thread_info,  <-- #define init_thread_info    (init_thread_union.thread_info)
           // init_thread_union은 init/init_task.c에 전역으로 선언
. . .

current_thread_info()
  return (struct thread_info *)(sp & ~(THREAD_SIZE - 1));   <- init_thread_info의 thread_info임.


INIT_TASK의 .stack / INIT_THREAD_INFO의 .task로 서로 연관되어 있다.




다음 long의 배수로 만드는 것이네.
((nr) + (8 * 4) - 1) / (8 * 4)

#define BITS_TO_LONGS(nr)   DIV_ROUND_UP(nr, BITS_PER_BYTE * sizeof(long))
#define DIV_ROUND_UP(n,d) (((n) + (d) - 1) / (d))   <- 비트 연산이 낫지 않나? 어떻게?


#define set_bit(nr,p)           ATOMIC_BITOP(set_bit,nr,p)
#define ATOMIC_BITOP(name,nr,p)     _##name(nr,p)

_set_bit(nr, p)               <- nr
bitop   _set_bit, orr         <- setbit.S 매크로
.macro  bitop, name, instr    <- macro
  분석해 보면 특정 연속된 word에서 word index 찾아 그 위치의 해당 비트를 orr로 설정 해주는 것인데,
  이렇게 직접 bitop을 어셈으로 호출한 이유가 ldrex, strex 때문인 듯 하다.


UNWIND(.fnstart)   <- divide by 0 같은 경우, 어디서 호출했는지 unwind table에 등록시키기 위해 사용
…
UNWIND(.fnend)
http://sourceware.org/binutils/docs/as/ARM-Unwinding-Tutorial.html
http://lkml.indiana.edu/hypermail/linux/kernel/1105.1/02577.html
http://sourceware.org/binutils/docs/as/ARM-Directives.html#arm%5ffnstart



#define set_bit(nr,p)           ATOMIC_BITOP(set_bit,nr,p)
#define clear_bit(nr,p)         ATOMIC_BITOP(clear_bit,nr,p)
#define change_bit(nr,p)        ATOMIC_BITOP(change_bit,nr,p)
#define test_and_set_bit(nr,p)      ATOMIC_BITOP(test_and_set_bit,nr,p)
#define test_and_clear_bit(nr,p)    ATOMIC_BITOP(test_and_clear_bit,nr,p)
#define test_and_change_bit(nr,p)   ATOMIC_BITOP(test_and_change_bit,nr,p)

bitop _set_bit, orr
bitop _clear_bit, bic
bitop _change_bit, eor


page_address_pool
page_address_map[LAST_PKMAP] <- 어디에 쓰는 것인가? cache 용도?
  #define LAST_PKMAP      PTRS_PER_PTE

현재 리눅스에서 사용하는 게 몇 단계 페이징인가?

INIT_LIST_HEAD(head_name)
list_add(달고싶은자료의.list, head_name) <- 항상 head 다음에 넣는다.

page_address_htable … hash table을 어떻게?


http://gcc.gnu.org/onlinedocs/cpp/Standard-Predefined-Macros.html
__STDC__ <- 컴파일러에 들어가긴 하는데, 이런 것들 어떻게 확인하나?

__glue(name,fn)
#ifdef __STDC__
#define ____glue(name,fn)   name##fn       <- 우리는 이거지 뭐...
#else
#define ____glue(name,fn)   name/**/fn     <- namefn이라는 심볼로 인식되지 않도록
#endif


static union { char c[4]; unsigned long l; } endian_test __initdata = { { 'l', '?', '?', 'b' } }; #define ENDIANNESS ((char)endian_test.l)




2012.12.15
----------

armv7 VIPT nonaliasing
  tag bit를 조금 더 사용해서 …


r8(PA) <= r8(VA) + r4(PA-VA)   --- head.S
PAGE_OFFSET (VA) -> PA로 변환한 결과가 PHYS_OFFSET. __pv_phys_offset
  (vexpress는 2G/2G split을 사용하여 CONFIG_PAGE_OFFSET로 0x80000000)
PHYS_OFFSET 을 __pv_phys_offset 에 저장


arch/arm/mach-vexpress/v2m.c
MACHINE_START 여러 개

__tagtable_begin, __tagtable_end 에 저장되어 있는 것은 tagtable. { tag; parse; }

head-common.S에서 넘어온 __atags_pointer를  참고해 PA로 변환해 tags에 저장

ATAGS : mandatory로 ATAG_MEM이 주어진다. size와 address.
http://www.simtec.co.uk/products/SWLINUX/files/booting_article.html

arch/arm/kernel/setup.c에서 ATAG_MEM 처리.

u-boot에서 ATAG를 통해 kernel에 parameter를 전달

	R0 => 0
	R1 => machine type
	R2 => ATAG의 base address
      		Physical memory address (mandatary)






2012.12.22
----------

__attribute__ ((used))   : inline assembly에서 사용될 거니까 다른 곳에서 명시적으로 호출하지 않아도 최적화 과정에서 남겨둬라
__attribute__ ((unused)) : 안 쓰이더라도 build할 때 warning을 찍지 말아라


size -= start & ~PAGE_MASK;      // 3K가 튀어 나왔다면 3K만큼을 size에서 깐다. 
bank->start = PAGE_ALIGN(start); // start를 align 해주는 부분

bank->size = size & ~(phys_addr_t)(PAGE_SIZE - 1);  // 실제로 round down 해주는 부분


#define tag_next(t) ((struct tag *)((__u32 *)(t) + (t)->hdr.size))
  이걸 왜 이런식으로 해? 명시적으로 안 써주고. t + (4 * size)
#define tag_size(type)  ((sizeof(struct tag_header) + sizeof(struct type)) >> 2)

/* untouched command line saved by arch-specific code */
boot_command_line
/* Untouched saved command line (eg. for /proc) */
char *saved_command_line;
/* Command line for parameter parsing */
static char *static_command_line;

cmd_line <- boot_command_line 복사
*cmdline_p = cmd_line 대입

순서?
setup_arch(&command_line) 에서 setup_machine_tags() 호출
  setup_machine_tags() 에서 from = default_command_line(=CONFIG_CMDLINE), strlcpy(boot_command_line, from, …)
    strlcpy(cmd_line, boot_command_line, …)
    *cmdline_p = cmd_line; (cmdline_p가 command_line)
setup_command_line(command_line) 에서
    strcpy (saved_command_line, boot_command_line);
    strcpy (static_command_line, command_line);

* ATAGS에 ATAG_CMDLINE이 포함되었다면
parse_tag_cmdline() 에서 ATAG로 넘어온 cmdline을  default_command_line 에 복사




2013.01.05
----------
EXPORT_SYMBOL
  /proc/ksyms
  module 에서 커널 내의 함수를 사용하기 위해 심볼 테이블을 만들어 둠.

  __ksymtab_strings 하나와 심볼마다 __ksymtab+SYM 를 두고 있음 (_gpl도 있고) ; __ksymtab
    찾을 때는 __*_strings에서 위치를 찾아 section의 주소를 찾고, 해당 심볼에 접근한다.
    
  typeof <- 함수에도 썼네?
  http://gcc.gnu.org/onlinedocs/gcc/Typeof.html

  __setup_param 매크로에서 .init.setup에 넣어주고, do_early_param에서 하나씩 뒤져가면서 실행한다.
  #define early_param() __setup_param  <- parameter와 실행할 함수쌍

  do_early_param에서 __setup_start ~ __setup_end 사이를 돈다.

  - console 살리기 전에 buffer에만 쌓아둔다. (printk 분석한 b조)

  earlyprintk parameter는 x86 등에만 들어간다.



2013.01.12
----------

Makefile에서
include/generated/utsrelease.h: include/config/kernel.release FORCE
    $(call filechk,utsrelease.h)

include/config/kernel.release 에는
3.6.0-rc1+

생성된 include/generated/utsrelease.h 에는
#define UTS_RELEASE "3.6.0-rc1+"



sort.c 함수 (1. heapify  2. sort - 큰 수를 빼서 배열의 가장 끝에 넣고, 다시 힙이 되도록 재구성을 반복)
  compare 함수와 swap 함수를 전달받아 사용한다.

  여기서는 물리주소로부터 pfn index를 구해 비교한다 (__phys_to_pfn)


meminfo에는 무엇을 저장하는가? meminfo를 sort 하는 이유?
  mem=SIZE@ADDR

bank의 용도는? 순전히 물리적인 개념으로만 사용되지 않는 게, highmem에서 vmalloc_min과 겹치면 bank를 하나 추가한다.


sanity_check_meminfo 에서 continue 하면 bank는 그대로 남아 있는 것 아닌가?
  struct membank *bank = &meminfo.bank[j];  // bank는 j번째 뱅크에 대한 포인터 (continue로 오면 j 증가 안 함)
  *bank = meminfo.bank[i];                  // i번째 뱅크값을 *bank에 넣는다. (i는 continues로 와도 증가. 따라서 continue로 오면 해당 뱅크가 무시된다.)


arm은 highmem을 안 쓰나? (depends on MMU)
  - 쓴다. 우선 high memory의 의미는 영구적으로 mapping (address space와 실제 physical memory 사이의 연결) 되지 않은 물리 메모리를 말한다.
  - arm은 4기가 주소 공간을 사용한다. 이 안에서 사용자 메모리 공간, 커널 공간 (memmory mapped IO 포함)을 사용하고 있다.
  - 큰 물리 메모리를 단다면, 전체 메모리를 다 영구 매핑하지 못한다는 말이다.

  - 코드상으로 보면 bank->start가 4기가 이상이면 highmem이다. (CONFIG_HIGHMEM이 켜 있든 안 켜 있든)
  - 이어 CONFIG_HIGHMEM이 켜져 있을 때 실행되는 코드에서 
    if (__va(bank->start) >= vmalloc_min ||             // bank 시작 주소가 vmalloc_min보다 크거나
        __va(bank->start) < (void *)PAGE_OFFSET)        // PAGE_OFFSET (RAM의 시작주소:VA)보다 작으면 highmem이다.
        highmem = 1;

결국 arm_lowmem_limit (start + size - 1)에 대한 가상주소 + 1을 구해와 high_memory에 저장하고,
memblock_set_current_limit()을 호출하여 memblock.current_limit에 저장한다.
  - memblock은 또 뭐야?
      memory 영역와 reserved regions에 대한 정보를 가지고 있다.
      memory 영역은 meminfo를 바탕으로 구성되며, overlap되었을 경우 merge해 하나의 region으로 나타낸다.
      reserved 영역은 kernel이 올라간 메모리, inited가 올라간 메모리처럼 예약된 공간을 나타낸다.

  vmalloc : 가상으로 연속  (vmalloc=size를 안 주면 erarly_vmalloc이 호출되지 않고, 기본으로 240이 된다.)
  kmalloc : 물리적으로 연속

vmalloc_min 의 용도는?  (왜 vmalloc과 겹치면 새로운 뱅크에 저장할까?)
  ff00 0000   (VMALLOC_END)    <- 왜 VMALLOC_END가 (16MB인지는 모르겠다)
-  f00 0000   (240 << 20)
-   80 0000   (VMALLOC_OFFSET)
------------------------
  ef80 0000   (vmalloc_min)


  * printk (KERN_CRIT, ...) 일 때는 while로 루프를 돈다 (B조 이야기)

  * (kernel 올라오면서 page table 에 매핑 어떻게 했었지? 커널 영역만 매핑 했나?)



2013.01.19
----------
  헷갈리면 안 될 것이
  1. kernel memory space
     vexpress 1/3, 2/2, 3/1 중에 2/2

  2. kernel에서의 실제 매핑 가능 메모리 영역


  sanity_check_meminfo() 에서 bank->start 등의 주소를 VA로 변환해서 판단하네

  arm kernel에서 물리 메모리를 얼마까지 잡을 수 있을 것인가?
    vexpress 2/2 split

  ld의 application 가상번지 시작위치 ???

  2기가 가까이 바로 잡을 수 있도록 하는 ...

  ZONE_NORMAL 물리주소 가상주소 1:1 mapping
  ZONE_HIGH   mapping table

  물리 메모리 인식시키는 방식
    - page table로 1:1 잡는 방식
    - lpae (4GB 이상의 방식)

  arm에서의 highmem은 우리의 경우 2GB까지???
    아무튼 물리 메모리 중 kernel에 1:1 mapping 할 수 없는 영역

  http://lwn.net/Articles/440221/

  arm_lowmem_limit ; 이 변수의 용도는? (물리주소)
    memblock에 current_limit을 설정할 때도 쓰인다.

  arch/arm/Kconfig
    config HIGHMEM 설명 참고

  CONFIG_HIGHMEM이 안 되어 있는데 highmem이 켜 있다면 (ULONG_MAX 초과), 그 뱅크를 빼고 다음 뱅크를 진행한다.


  bank의 메모리가 겹치게 들어왔다면 어떻게 되나?


  * 현재 라인이 macro 중 어디 안에 들어가 있는지 보여주면 좋을 것 같다.


  setup.c의 cacheid_init에서 cacheid를 CACHEID_VIPT_NONALIASING 로 설정했음
  CACHEID_VIPT_ALIASING

  VIVT
  aliasing 문제에 대해 알아보자. ; 여러 virtual address가 하나의 physical address에 물려 있어서 coherency problem이 발생한다.

  VIPT 에서는 tag가 물리주소라 aliasing을 검출할 수 있다?
    vipt-nonaliasing
    vipt-aliasing

  MMU corelink400

  sanity_check_meminfo(); <- 결국 high_memory을 설정
  arm_lowmem_limit를 memblock의 current_limit으로 설정한다.
  memblock을 어떻게 사용하나?

  arm_memblock_init(&meminfo, mdesc)
    memento는 arm_add_memory에서 bank 선언할 때 나왔다.
    mdesc는 setup_arch 내의 지역변수인데, 


  meminfo의 bank의 정보(nr_banks, bank - start/size/highmem)를 돌면서 memblock_add로 memblock에 추가.
  (memblock ; logical memory block. region이라는 논리적 공간)
    memblock.memory에 region을 추가한다.

  base, end <- meminfo 에서 꺼내온 정보들


  memblock_add_region 에서 첫번째는 counts the number of regions needed to accommodate the new data, 두 번째는 실제 추가 (첫번째는 추가해야 할 region을 센다)





2013.02.16
----------
Cortex a series PG MMU

level-2  PGD, PTE     
level-3  PGD, PMD, PTE  (LPAE)

arch/arm/include/asm/pgtable-2level.h
hw : PGD (4096), PTE (256)
linux : three level page table. 2단계 페이지 테이블 구조에도 맞는다. 원래 리눅스 3개인데 2개(PGD, PTE)만 쓴다.

linux 에서는 first level에서 2048개, 각각 8bytes (second level에 대한 2개의 pointer)
           second level에서 512개

실제 페이지 디렉터리의 각 엔트리는 1MB로 대응하지만, ARM용 리눅스 커널에서는 2MB 단위로 엔트리들을 관리한다.

  protection_map[] 용도?
  mem_types[MT_LOW_VECTORS]


  prot_l1 하드웨어용 pte값을 저장하는 곳


build_mem_type_table <- 이건 뭔가?


mem_types의 용도는?

mem_types에 들어가는 정보들을 만들어 주고,
  kern_pgprot = user_pgprot = cp->pte     // cache policy 같은 것으로 설정
  kern_pgprot |= L_PTE_SHARED;
mem_types의 각 멤버의 속성에 지정해준다. (mem_types[MT_LOW_VECTORS] 처럼)

    208 static struct mem_type mem_types[] = {
    209     [MT_DEVICE] = {       /* Strongly ordered / ARMv6 shared device */
    210         .prot_pte   = PROT_PTE_DEVICE | L_PTE_MT_DEV_SHARED |
    211                   L_PTE_SHARED,
    212         .prot_l1    = PMD_TYPE_TABLE,
    213         .prot_sect  = PROT_SECT_DEVICE | PMD_SECT_S,
    214         .domain     = DOMAIN_IO,                                                                                                                                            
    215     }, 

pgprot_user, pgprot_kernel?


prepare_page_table
  #define KERNEL_RAM_VADDR    (PAGE_OFFSET + TEXT_OFFSET)  ; 0x80000000 + 0x8000
  .equ    swapper_pg_dir, KERNEL_RAM_VADDR - PG_DIR_SIZE   ; 0x80008000 - 0x4000


#define pgd_index(addr)     ((addr) >> PGDIR_SHIFT)        ; PGDIR_SHIFT는 21. 2MB단위의 인덱스
#define pgd_offset(mm, addr)    ((mm)->pgd + pgd_index(addr)) ; pgd의 pgd_index를 더해 pgd에서의 entry 위치(주소)를 구한다.
#define pgd_offset_k(addr)  pgd_offset(&init_mm, addr)


4level일 경우 (LPAE?)
PGD PUD PMD PTE

현재 2level-page의 경우 PUD, PMD는 투명하게 처리된다.
2MB

clean_pmd_entry
  tlb_op (TLB_DCLEAN, …)

B4.1.46 DCCMVAC, Data Cache Clean by MVA to PoC, VMSA
  MVA에서 PoC까지
  Modified Virtual Address (MVA), point of coherency (PoC) 

MVA
The term Modified Virtual Address (MVA) relates to the Fast Context Switch Extension (FCSE) mechanism, described in Appendix J Fast Context Switch Extension (FCSE). When the FCSE is absent or disabled, the MVA and VA have the same value. 

PoC
  Point of Coherency

(잠깐) 이 차이가 뭐였지? cache flush / clean
  invalidate

prepare_page_table
  0 ~ MODULES_VADDR
    ~ PAGE_OFFSET  (XIP_KERNEL이 아니면 이어서…)
  memblock.memory.regions[0]의 끝주소 ~ VMALLOC_START (VMALLOC_START는 high_memory 다음 8MB align 주소)
   이 영역들에 해당하는 pmd를 클리어(pmd pointer를 0으로 초기화 해주고, clean)
   (잠깐, memblock 첫번째 region에 kernel이 올라가 있는 거였나?)


map_lowmem
  map_desc : page table mapping constructs...












2013.02.23
----------

memblock.region
  merge…


arch/arm/mm/proc-v7.S
__v7_proc __v7_ca9mp_setup

arch/arm/mm/tlb-v7.S
define_tlb_functions v7wbi, v7wbi_tlb_flags_up, flags_smp=v7wbi_tlb_flags_smp

#define v7wbi_tlb_flags_smp (TLB_WB | TLB_DCLEAN | TLB_BARRIER | \
             TLB_V7_UIS_FULL | TLB_V7_UIS_PAGE | TLB_V7_UIS_ASID)
D0380000


Rn AND Operand2에서 CPSR 플래그 업데이트
ne, Not equal. Z==0

PTE_HWTABLE_OFF + PTE_HWTABLE_SIZE
#define PTRS_PER_PTE        512
#define PTRS_PER_PMD        1
#define PTRS_PER_PGD        2048

#define PTE_HWTABLE_PTRS    (PTRS_PER_PTE)
#define PTE_HWTABLE_OFF     (PTE_HWTABLE_PTRS * sizeof(pte_t))
#define PTE_HWTABLE_SIZE    (PTRS_PER_PTE * sizeof(u32))

memblock_alloc_base 4096, 4096, 0
memblock_alloc_base_nid(size, align, max_addr, MAX_NUMNODES = 1);
memblock_find_in_range_node(0, max_addr, size, align, nid)
                                 0       4096  4096    1

phys_addr_t __init_memblock memblock_find_in_range_node(phys_addr_t start,
                    phys_addr_t end, phys_addr_t size,
                    phys_addr_t align, int nid)
0, 0=>memblock.current_limit, 4096, 4096, 1

                                     지역 변수 this_start, this_end의 주소를 넣는다
for_each_free_mem_range_reverse(i, nid, &this_start, &this_end, NULL)

                           ?, 1,    0,      memblock.current_limit, NULL
__next_free_mem_range_rev(&i, nid, p_start, p_end, p_nid)

                 i = (u64)ULLONG_MAX
                           &i, 1, &this_start, &this_end, NULL
void __init_memblock __next_free_mem_range_rev(u64 *idx, int nid,
                       phys_addr_t *out_start,
                       phys_addr_t *out_end, int *out_nid)


paging_init 에서 create_mapping

(참석 6인)



2013.03.02
----------

  - memblock dump를 켜서 실행해볼 것

paging_init
  map_lowmem
    create_mapping			<- 2MB 단위로 loop
      alloc_init_pud			<- pud는 pgd 동일하므로 next는 넘어온 end와 동일하게 수행된다.
        alloc_init_section		<- end도 정렬되지 않으면 pte를 생성한다. 그렇다면 2MB 모두 pte생성.
          alloc_init_pte
            early_alloc
              early_alloc_aligned    	<- __va(pa)로 리턴함
                memblock_alloc		<- memblock_alloc은 reserved에 넣어준다.
                  memblock_alloc_base
                    __memblock_alloc_base
                      memblock_alloc_base_nid
                        memblock_find_in_range_node
                          for_each_free_mem_range_reverse
                            __next_free_mem_range_rev

 mem->cnt : 1
 rsv->cnt : 3

 mi : memory.regions    cnt-1
 ri : reserved.regions  cnt   <- ri는 새로 reserved로 넣어줄 부분이니까 cnt로 잡았다.


kernel 실행코드 영역, initrd, swapper_pg_dir, device tree(NULL), chip마다 사용하는 영역 등을 memblock.reserved에 넣음
  -> reserved에 넣었다고 memory에서 빼진 않음


for_each_free_mem_range_reverse
  초기조건 : i = ULLONG_MAX, __next_free_mem_range_rev(&i, nid, p_start, p_end, p_nid);
  종료조건 : i != ULLONG_MAX가 거짓이면…

if (r_end <= m_start)  ; m_start
  break;
if (m_end > r_start)   ; r_start는 이전 reserved region의 end 주소이자, 앞으로 reserved로 넣을 영역
  …


kernel.h에 
#define clamp(val, min, max) …
  val을 최소값을 min으로, val의 최대값을 max로

#define __round_mask(x, y) ((__typeof__(x))((y)-1))
#define round_up(x, y) ((((x)-1) | __round_mask(x, y))+1)
#define round_down(x, y) ((x) & ~__round_mask(x, y))
  round_down(x,y)   <- x는 align할 주소, align은 단위
왜 round_down일까?
  최소 요구 크기를 충족시키는 align된 메모리 시작 주소를 

this_start, this_end ; 사용 가능한 영역을 리턴


Documentation/printk-formats.txt
  %pF   <- __builtin_return_address 같은…


arch/arm/include/asm/pgtable-2level.h
  아직 내가 이해 못한 부분이
    왜 hwtable과 linux pt를 분리해 둔 것인가?
    사이즈는 왜 512여야 하는 것인가?


Cortex-A series PG p.139
build_mem_type_table 함수에서  t->prot_l1 |= PMD_DOMAIN(t->domain); 을 세팅해줌.



2013.03.09
----------
tst    <- bit and. 검사를 원하는 비트를 전달
XXXne  <- 이것으로 검사

MOVS 명령을 사용할 때 Rd가 R15인 경우에는 SPSR의 값이 CPSR로 복사가 되어 Exception 복구 명령에 사용되기도 한답니다. (Exception 쪽 보시고 난 후엔 아하~ 하실 거에요. ) 



2013.03.16
----------
teq    <- xor

<- 오늘 본 코드 이해 다 못했음.
ldrex, strex ; STREX{cond} Rd, Rt, [Rn {, #offset}] 단독 수행시 Rd가 0. 아니면 1.
http://en.wikipedia.org/wiki/Load-link/store-conditional
http://www.iamroot.org/xe/66152

cmpxchg
http://en.wikipedia.org/wiki/Compare-and-swap

TLS가 뭐지? Thread Local Storage
  Documentation/arm/kernel_user_helpers.txt

.rep  (.repr은 확실히 반복 코드인데…)
.endr


arch/arm/mm/proc-v7.S
.macro __v7_proc initfunc, mm_mmuflags = 0, io_mmuflags = 0, hwcaps = 0

arch/arm/mm/cache-v7.S
.macro define_cache_functions name:req
.long   \name\()_coherent_kern_range

이 파일 위쪽에 다 써 놓고, 맨 아래 define_cache_functions v7 로 macro를 호출하는군.

sigreturn handler
http://studyfoss.egloos.com/5182475


include/asm/assembler.h 에서 #define USER(x…) 에서 __ex_table은 뭐를 저장하는 곳?
9001f는 호출한 arch/arm/mm/cache-v7.S 에 있는 label이다.

DOMAIN 이제 없어질 예정이라고.. v7부터 안 쓴다.


arm_lowmem_limit = bank->start + bank->size;
high_memory = __va(arm_lowmem_limit - 1) + 1;



2013.03.23
----------

devicemaps_init
  struct map_desc map
    map 구조체의 정보를 채워 create_mapping 함수 호출 ; create_mapping 함수는 page table을 채우는 함수






2013.03.30
----------

ct_ca9x4_io_desc

vm_area_add_early


vm_area_addr_early로 각각 추가

/* 2MB large area for motherboard's peripherals static mapping */
#define V2M_PERIPH 0xf8000000

/* Tile's peripherals static mappings should start here */
#define V2T_PERIPH 0xf8200000


fill_pmd_gaps


unified tlb
instruction tlb, data tlb

 Multiprocessor effects on TLB maintenance operations on page B3-1379.


arm_bootmem_init
  boot_pages - pfn을 비트맵으로 표현하기 위해 필요한 페이지수

contig_page_data의 의미 (contiguous)

paging_init
devicemaps_init, kmap_init 완료, bootmem_init 보는 중


(추가)
mm/bootmem.c
struct pglist_data __refdata contig_page_data = { … }
    #define __refdata        __section(.ref.data)       <- .ref.data로 섹션지정. ref 섹션은?
    # define __section(S) __attribute__ ((__section__(#S)))

init_bootmem_node(pgdat, __phys_to_pfn(bitmap), start_pfn, end_pfn)
  pgdat 초기화 (bitmap 위치도 node_bootmem_map에 채워줌)



2013.04.06
----------

cpsid i  <- 올 수 있는 bit는 a, i, f 3가지
ARM.pdf 1147
A, bit[8]  Asynchronous abort mask bit.
I, bit[7]  IRQ mask bit.
F, bit[6]  FIQ mask bit.

bx lr ; subroutine에서 돌아갈 때 쓰는 코드.

test_and_set_bit
  bitops ; bit 연산을 직접 assembly로 구현해 놓았다.



gcc -dM -E - < /dev/null



2013.04.13
----------

enum zone_type  <- config에 따라 zone 이 정해짐.

(잠깐, memblock의 reserved 잡을 때 memory 영역에서 빠지나?)
min : meminfo 의 첫 pfn, max_low 마지막 pfn
pfn의 수행시zone_size    : max_low - min
zhole_size   : hole의 pfn. 영문 주석을 보면 holes = node_size - sum(bank_sizes)

pg_data_t *pgdat;
pgdat = NODE_DATA(0);
  (bootmem은 pgdat->bdata 만 해줬음)

typedef struct pglist_data { … } pg_data_t;
  node_spanned_pages : 홀을 포함하는 물리 page의 전체 개수 (NUMA일 경우 다 합해서.)
  node_present_pages : 홀을 뺀 물리 pages의 전체 개수


http://studyfoss.egloos.com/5226996
http://www.mjmwired.net/kernel/Documentation/kbuild/modules.txt

#define __ref            __section(.ref.text) noinline
#define __init_refok     __ref

ref에 있는 섹션은 .init, .exit 코드를 참조해도 modpost 단계에서 에러가 발생하지 않는다.


static bool __section(.data.unlikely) __warned;
  .data.unlikely 섹션에 모아두는데, 

unlikely(x)	__builtin_expect(!!(x), 0)
__builtin_return_address (level)
  -> 나중에 실제 어떤 코드인지 확인해 보자.

WARN_ON

preemption_disable
  preempt_count를 증가시킨다. 0이면 preemptable  <- 스케줄러에서 preemptable을 검사할 때 이걸 보나?

#define preempt_count() (current_thread_info()->preempt_count)


http://studyfoss.egloos.com/5682616
https://lwn.net/Articles/508991/
http://www.kernel.org/doc/Documentation/volatile-considered-harmful.txt
#define ACCESS_ONCE(x) (*(volatile typeof(x) *)&(x))


unwind_backtrace () 보는 중 끝냈음


Module.symvers




2013.04.20
----------

include/linux/mm_types.h
struct page { … }



2013.04.27
----------

arm_bootmem_free
    free_area_init_node
        alloc_node_mem_map 완료     <— mem_map 할당
        free_area_init_core 분석 중

20130427: paging_init: ... free_area_init_core 분석 중



2013.05.04
----------
pageblock???
  왜 PB_migrate만 들어 있나?
  pageblock이 필요한 게 비트 3개가 필요.

page movable도 좀 봐야지.
Documentation/memory-hotplug.txt
Documentation/vm/page_migration


pfn이 pageblock_nr_pages 단위로 떨어지는 놈에 대해서만
  set_pageblock_migratetype (page, MIGRATE_MOVABLE)로 호출.

    set_pageblock_flags_group을 호출
      PB_migrate ~ PB_migrate_end (0~2)사이
        bitidx (page block nr에 해당하는 index) + start_bitidx로 비트위치를 찾아
        flag인 비트는 set, 그 외는 clear. 여기서 flags는 MIGRATE_MOVABLE이다.



2013.05.11
----------
__flush_dcache_page
  __cpuc_flush_dcache_area  ==  v7_flush_kern_dcache_area

define_cache_functions v7

clean, flush
[출처] http://www.iamroot.org/xe/?mid=Kernel_4_ARM11&page=3&listStyle=gallery&document_srl=5705

[Flush] : ------------------------------------------------------------- 
- 저장되어 있는 어떤 데이터를 0으로 클리어 시킨다. 
- 캐시라인 안에 있는 유효 비트를 0 으로 클리어 해준다. 
- <주의점> 
. Write-Back 방식을 사용할 경우, Flush 전에 Clean 을 해야함 
(왜) 데이타 손실이 발생한다. 


[Clear] :-------------------------------------------------------------- 
캐시로 부터의 더티 캐시 라인의 값을 강제로 주 메로리에 쓴 다음 
캐시 라인 안에 있는 더티 비트를 0으로 초기화한다. 
- 즉, 주메모리에 캐시의 데이터를 저장하는 작업 


[Flush ,Clear 목적 ] :------------------------------------------------- 
시스템의 메모리 설정을 변경할 할 경우(아래의 경우) Flush나 Clean을 해준다. 

- 접근 권한 
- 캐시, 버퍼 정책 변경 
- 가상 주소 리매핑하는 동작 


[부연 설명] ----------------------------------------------------------- 
- 유효비트 : 
. 캐시라인이 활성화 되어 있음을 표시 , 
. 주메모리에서 처음 읽어온 데이터를 포함 하고 있음 
. 현재 프로세서 코어가 사용 가능하다는 의미 

- 더티 비트 : 
. 캐시 라인이 주메모리 안에 저장된 값과 다른 데이터를 포함하는지 결정한다. 
. '1' 이면 주메모리 와 캐시 메모리 내용이 다름 


[결론] ------------------------------------------------------------- 
2008년 1월12일에 의문점은 아래와 같이 간단히 결론 내면 되겠네요. 
- FLUSH : 그냥 지움 
- CLEAN : 주메모리에 옮기고 난 후 , 지움


vivt
vipt

cache color
  http://www.spinics.net/lists/arm-kernel/msg19798.html


pgprot_kernel = __pgprot(L_PTE_PRESENT | L_PTE_YOUNG | L_PTE_DIRTY | kern_pgprot);

XN



2013.05.18
----------
paging_init
    __flush_dcache_page
        flush_pfn_alias
            set_top_pte

MCR<c> <coproc>, <opc1>, <Rt>, <CRn>, <CRm>{, <opc2>}
MCRR<c> <coproc>, <opc1>, <Rt>, <Rt2>, <CRm>



/** 20120818 부트로더 정보(ID, ATAGS) 저장**/
mov r7, r1          @ save architecture ID
…
mov r3, r7

decompress_kernel() <- arch_id
machine_arch_type은 CONFIG_MACH_XXX 없을 경우 decompress_kernel에서 넘어온 값

mdesc = setup_machine_tags(machine_arch_type);
    for_each_machine_desc(p)   <- v2m.c

arch/arm/tools/mach-types
# machine_is_xxx    CONFIG_xxxx     MACH_TYPE_xxx       number
vexpress        MACH_VEXPRESS       VEXPRESS        2272





arch_write_lock



iotable_init
  vmlist 초기화
vm_area_add_early로 vmlist에 등록. ct_ca9x4_io_desc에 있는 것.

scu controller, .handle_irq 등록한 
gic_handle_irq


qemu vexpress 참고
https://developer.mozilla.org/en-US/docs/Developer_Guide/Virtual_ARM_Linux_environment
https://wiki.linaro.org/PeterMaydell/QemuVersatileExpress
https://wiki.linaro.org/Boards/Vexpress
http://www.tiedyedfreaks.org/eric/src/linux/Documentation/devicetree/bindings/arm/vexpress.txt


(추가) iomem_resource
resource 구조체. io memory 리소스들의 트리 상 루트.
http://blog.daum.net/english_100/80

request_standard_resources
  request_resource(&iomem_resource, res);





2013.06.01
----------
clocks_calc_mult_shift

    for (sft = 32; sft > 0; sft--) {
        tmp = (u64) to << sft;
        tmp += from / 2;
        do_div(tmp, from);
        if ((tmp >> sftacc) == 0)
            break;
    }

from 24MHz
to   1000000000 (0x3b9aca00)

tmp  1000000000 0x00000000
   += 12MHz


static DEFINE_TIMER(sched_clock_timer, sched_clock_poll, 0, 0);




machine_desc
  <- v2m.c

MACHINE_START(VEXPRESS, "ARM-Versatile Express")
  .nr = MACH_TYPE_VEXPRESS
  .name = "ARM-Versatile Express"


struct clock_data {
    
};


  /* calculate the mult/shift to convert counter ticks to ns. */
  clocks_calc_mult_shift(&cd.mult, &cd.shift, rate, NSEC_PER_SEC, 0);


epoch랑 jiffies의 상관관계는?
  jiffies : timer interrupt가 발생할 때마다 1씩 증가
  epoch   : 한 세대? time quantum 소비에 대한? 신기원 이후의 …?
            1970-01-01 이후…?

  HZ -> 1초에 100번, 10ms resolution timer를 사용한다.
  sched_clock_timer.data = msecs_to_jiffies (w - (w/10));
      (m + (MSEC_PER_SEC / HZ) - 1) / (MSEC_PER_SEC / HZ)     ____ (m + 10 - 1) / 10

    m / (1000 / 100) = m / 1000 * 100 = 초 * (1/주기) 몇 tick이냐...


    timers/highres.txt 는 뭐야?

리눅스 64byte, cpu는 32byte라 overflow 발생해서 초기화 될텐데,
그 즈음에 다시 초기화를 시켜줘야 하는데, ...



2013.06.08
----------

20130601: setup_arch: 종료(정리 필요)

kernel/cpu.c
초기화를 어디서 해주는 거지?
cpu_possible_mask
cpu_online_mask
cpu_present_mask


2013.06.15
----------

pcpu_alloc_alloc_info - allocate percpu allocation info
지난 주에 마지막으로 본 함수

struct pcpu_alloc_info
  전체 정보를 가지고 있는 녀석인가?
  마지막에 groups[]가 포인터로 존재하고,

struct pcpu_group_info
  unsigned int *cpu_map; /* unit->cpu map, empty entries contain NR_CPUS */

pcpu_alloc_alloc_info


upa /* units_per_alloc */
  할당 단위.

nr_units는 각 그룹의 group_cnt의 합.


cpu_map  <- 각 그룹은 자신 그룹에 해당하는 시작위치를 갖고 있다.

그룹을 순회하며
gi->base_offset = unit * ai->unit_size;    // gi->base_offset을 대입 (unit_size * unit 개수)
unit += gi->nr_units;  // 다음 loop을 위해 그룹들의 nr_units를 누적

group_map[0,1,2,3] = 0;   // 각 cpu가 몇 번 group이냐를 나타내는 map

gi->cpu_map[gi->nr_units++] = cpu;
   // 각 group의 cpu_map은 몇 번 cpu를 갖고 있는지 나타냄


pcpu_embed_first_chunk
pcpu_page_first_chunk


gi->nr_units /* aligned # of units */



min_unit_size = max_t(size_t, size_sum, PCPU_MIN_UNIT_SIZE);
alloc_size = roundup(min_unit_size, atom_size);

// alloc size에 unit이 몇 개 들어가느냐
upa = alloc_size / min_unit_size;
ai->unit_size = alloc_size / upa;


* areas는 그룹 단위로 할당 받은 크기. 나중에 unit 단위로 위치를 가리킨다.
* base = min(ptr, base); loop을 돌면서 group 단위로 받은 크기 중 가장 작은 크기
ai->groups[group].base_offset = areas[group] - base


ai->unit_size는 32KB

loop을 돌면서 static 영역을 그룹의 각 cpu에 해당하는 영역에 복사해준다.



include/linux/init.h
#define __initdata __section(.init.data)



- alloc_bootmem과 alloc_bootmem_nopanic의 차이는?

kernel/smp.c
int nr_cpu_ids __read_mostly = NR_CPUS;
   nr_cpu_ids는 실제 cpu 개수가 더 작으면 그게 들어가고…



ai->groups[group].base_offset = areas[group] - base; // areas는 group당 할당받은 크기
  base에서부터 얼마나 떨어져 있느냐 offset으로 구해왔음.

cpu, unit이 차이? unit은 [0 1 2 3] [4 5 6 7] 순서대로 올라가는 녀석.
                cpu는 그렇지 않을 수도 있는 녀석.
unit_map[cpu]

base_offset




  * 추가 정리
김남형 블로그 per-cpu
http://studyfoss.egloos.com/5375570
http://studyfoss.egloos.com/5377666

arch/arm/kernel/vmlinux.lds.S
    PERCPU_SECTION(L1_CACHE_BYTES)

arch/arm/kernel/vmlinux.lds

<linux/percpu.h>
<asm-generic/percpu.h>


start_kernel()에서
setup_per_cpu_areas()
    pcpu_embed_first_chunk(reserved_size, dyn_size, atom_size)
           /* PERCPU_MODULE_RESERVE = 8k, PERCPU_DYNAMIC_RESERVE = 12k, PAGE_SIZE = 4k) */

        pcpu_build_alloc_info(reserved_size, dyn_size, atom_size)
            ai = pcpu_alloc_alloc_info()
            /* ai의 멤버를 채운다. */

            for (0 ~ nr_groups) /* ai->groups[group] 을 순회하며 각 gi를 채운다. */
        size_sum = ai->static_size + ai->reserved_size + ai->dyn_size;
        areas_size = PFN_ALIGN(ai->nr_groups * sizeof(void *));
        areas = alloc_bootmem_nopanic(areas_size);

        /* allocate, copy and determine base address */
	for (0 ~ nr_groups)
            
        /*
         * Copy data and free unused parts.  This should happen after all
         * allocations are complete; otherwise, we may end up with
         * overlapping groups.
         */
	for (0 ~ nr_groups)

        /* base address is now known, determine group base offsets */
	for (0 ~ nr_groups)

        rc = pcpu_setup_first_chunk(ai, base);  /* 아래에 정리 */

    delta = (unsigned long)pcpu_base_addr - (unsigned long)__per_cpu_start;
    for_each_possible_cpu(cpu)
        __per_cpu_offset[cpu] = delta + pcpu_unit_offsets[cpu];
        /* 여기서 per_cpu_offset(x)으로 찾아 쓸 값을 설정한다. */


/*
 * percpu first chunk를 설정한다.
 *   (first chunk: kernel에서 사용하는 static per-cpu를 표현하는 chunk)
 * chunk 자료구조를 할당하고 초기화.
 */
pcpu_setup_first_chunk(ai, base)

    pcpu_nr_groups = ai->nr_groups;
    /* 좌변은 전역 변수, 우변은 alloc_bootmem으로 할당 받은 메모리 공간이며, 초기화됨  */
    pcpu_group_offsets = group_offsets;
    pcpu_group_sizes = group_sizes;
    pcpu_unit_map = unit_map;
    pcpu_unit_offsets = unit_off;


pcpu_setup_first_chunk 에서 schunk와 dchunk가 각각 만들어 지고, dchunk가 pcpu_first_chunk가 된다.
그리고 pcpu_chunk_relocate(pcpu_first_chunk, -1);를 호출해 size에 맞는 slot으로 chunk를 이동시킨다.

그럼 schunk는 어디에 위치하나?



struct pcpu_chunk {
    struct list_head    list;       /* linked to pcpu_slot lists */
    int         free_size;  /* free bytes in the chunk */
    int         contig_hint;    /* max contiguous size hint */
    void            *base_addr; /* base address of this chunk */
    int         map_used;   /* # of map entries used */
    int         map_alloc;  /* # of map entries allocated */
    int         *map;       /* allocation map */
    void            *data;      /* chunk data */
    bool            immutable;  /* no [de]population allowed */
    unsigned long       populated[];    /* populated bitmap */
};

사용 중인 공간은 음수, 여유공간은 양수로 표시
map[0] = -1024; map[1] = 64; map[2] = -128; …





어떤 포인터 중에서 어떤 cpu에 해당하는 변수의 위치
#define per_cpu_ptr(ptr, cpu)   SHIFT_PERCPU_PTR((ptr), per_cpu_offset((cpu)))

#define SHIFT_PERCPU_PTR(__p, __offset) ({              \
    __verify_pcpu_ptr((__p));                   \
    RELOC_HIDE((typeof(*(__p)) __kernel __force *)(__p), (__offset)); \
        /* 결국 ptr + off */
})



주안점
  - percpu 필요성
  - 용어의 정의
    chunk - unit (???)
	DFL 개수의 배수만큼 할당된 메모리 공간에 대한 descriptor
    group - cpu (???)
  - percpu 변수 사용
    1) 선언 : 동적, 정적
    2) 사용 

pcpu_alloc	; 동적 할당


pcpu_chuck_slot ; chunk의 free_size 기준으로 slot의 index를 뽑아온다. (chunk와 slot의 관계는?)


/*
 * percpu first chunk를 설정한다.
 *   (first chunk: kernel에서 사용하는 static per-cpu를 표현하는 chunk)
 * chunk 자료구조를 할당하고 초기화.
 */
pcpu_setup_first_chunk

first chunk을 제외한 나머지 chunk들은 이후 vmalloc 주소 공간에 배치되는데


percpu

2.6.30 버전에서부터 동적 percpu 영역의 할당과 정적 percpu 영역의 할당 방식이 통합되어
동일한 인터페이스를 통해 이용할 수 있게 되었다.
percpu 영역은 내부적으로 chunk라는 단위로 관리되며	<- 정량적인가?
각 chunk는 하나의 CPU마다 부여된 unit으로 이루어진다.
하지만 NUMA 시스템의 경우 각 CPU는 서로 다른 노드에 속할 수 있으므로
같은 노드에 속한 CPU (unit)들은 다시 group으로 묶이게 된다.


first chunk가 할당되고 나면 pcpu_setup_first_chunk() 함수가 호출되어
다음과 같은 percpu에 관련된 정보들을 모두 저장해 두고 이 후의 할당 시에 참조하도록 한다.
  pcpu_base_addr: first chunk가 할당된 가상 주소
  pcpu_nr_groups: percpu group의 수 (NUMA node의 수)
  pcpu_group_offsets: 각 group의 시작 offset을 저장한 테이블
  pcpu_group_sizes: 각 group의 크기를 저장한 테이블
  pcpu_nr_units: percpu unit의 수 (CPU의 수)
  pcpu_unit_map: cpu 번호를 통해 unit 번호를 알아내기 위한 테이블
  pcpu_unit_offsets: 각 unit의 시작 offset을 저장한 테이블
  pcpu_unit_size: unit의 크기
  pcpu_atom_size: page 할당을 위한 최소 단위
  pcpu_nr_slots: chunk 관리를 위한 slot의 수








2013.06.22
----------

percpu



2013.06.29
----------

start_kernel
  setup_per_cpu_areas 완료
  build_all_zonelists
    nr_free_pagecache_pages



2013.07.06
----------

start_kernel
  build_all_zonelists
    nr_free_pagecache_pages

stop_machine 보는 중.

get_online_cpus
  might_sleep
    might_resched
    
  CONFIG_PREEMPT_VOLUNTARY

  CONFIG_PREEMPT_NONE      <- KConfig를 보면 default로 되어 있음.
    왜? 2.6부터 선점형 커널을 지원한다고 들었는데?

  clrex의 사용.

  mutex_lock 보는 중

  - rcu_lock은 날짜를 잡아 보자.

  mutex의 owner
    owner_running에서 lock->owner 검사와 return owner->on_cpu 사이에 barrier() 하는 이유???
    task_struct의 on_cpu의 의미...


  resched_task
      set_tsk_need_resched
      set_tsk_thread_flag(tsk,TIF_NEED_RESCHED);

scheduling feature true/false로 지정
kernel/sched/features.h



	* __schedule
		context_switch
			prepare_task_switch
			switch_mm
			switch_to
			finish_task_switch

	* __schedule 을 호출하는 함수들
		schedule
		preempt_schedule
		preempt_schedule_irq
		__cond_resched	<- _cond_resched에서 should_resched()일 때. <- cond_resched <- 








2013.07.06
----------
  mutex_lock 분석 중.
      mutex_lock을 바로 획득했을 경우 atomic_cmpxchg
      owner가 있어 spin_on_owner로 대기할 경우



2013.07.13
----------
  mutex 분석 중.
      owner가 바뀌어 wait list로 들어가야 할 경우
      wait_list에 추가. atomic_xchg

  TASK_INTERRUPTIBLE, TASK_UNINTERRUPTIBLE, TASK_KILLABLE …
  faskpath로 mutex_lock_common을 호출할 경우 TASK_UNINTERRUPTIBLE로 호출한다. 
  http://www.test104.com/kr/tech/3844.html


  schedule 함수는 나중에…

	preempt_enable()
		: preempt_disable에 대응되어 선점 가능 상태로 만든다.

		preempt_enable_no_resched();
		barrier();
		preempt_check_resched();	// 선점불가 상태에서는 바로 리턴된다.

	might_sleep
		: "explicit preemption points"를 더 많이 두어 latency를 줄이고자 할 때 사용.
		  시간이 많이 걸리는 작업 전에 자발적으로 스케쥴링을 실행

		# define might_sleep() do { might_resched(); } while (0)
		# define might_resched() _cond_resched()

	need_resched
		: thread_info에서 resched flag를 검사해 scheduling이 필요한지 검사하는 함수

		return unlikely(test_thread_flag(TIF_NEED_RESCHED));

	should_resched
		: 현재 task가 스케쥴링 되어야 하며 선점 중이 아닌지 검사.

		return need_resched() && !(preempt_count() & PREEMPT_ACTIVE);

	__cond_resched
		: 현재 task가 선점 중임을 표시하고, 스케쥴러를 호출한다.

		add_preempt_count(PREEMPT_ACTIVE);
		__schedule();
		sub_preempt_count(PREEMPT_ACTIVE);

	_cond_resched
		: resched

		if (should_resched()) {
			__cond_resched();
			return 1;
		}
		return 0;

	kernel 선점
		: __irq_svc (supervisor 상태에서 irq 발생)에서 irq_handler 처리 후,
		  TIF_NEED_RESCHED 되어야 한다면 svc_preempt로 처리한다.

		svc_preempt:
			preempt_schedule_irq	// 선점불가 상태에서는 바로 리턴된다.


  IPI .. Inter-Process Interrupt

  vexpress는
  get_irqnr_preamble



2013.07.20
----------
  p->on_cpu
  p->on_rq


ttwu_do_activate

ftrace <- 분석 안 함

CONFIG_PERF_EVENTS
  perf_sw_event

  kernel/trace/trace_*
  tools/perf/*
  tools/perf/design.txt

CGROUP_SCHED
  Group CPU scheduler

sched_feat(x) <- 정의된 목록 확인은 어디서? kernel/sched/features.h

sched_domain…

sched_clock 

lock-less list.  … llist.h


workqueue
  struct worker
    pool

struct completion

협의내용
  o stop_machine은 추후 다시 보자.
  o wiki 활성화
  o 이전에 다시 보기로 한 내용을 정리하자. wiki로.
    review 시점 - 



2013.07.27
----------

highest_zoneidx의 필요성?



notifier chain 이름
cpu_chain
    cb:  page_alloc_cpu_notify
    pri: 0

참고: tick_init
clockevents_chain
    cb:  tick_notify
    pri: 0


__module_param_call
   … __section__ ("__param")  <- __param은 vmlinux.lds에 …

setup_arch
  parse_early_param
    parse_early_options
      parse_args "early options"  <- pr_debug 사용할 때 출력
      parse_one

core_param
  __module_param_call     <- 여러 함수에서…

module_param
  module_param_named
    module_param_cb
      __module_param_call

#define module_param_call

kernel/params.c
#define STANDARD_PARAM_DEF
  struct kernel_param_ops param_ops_##name

module_param /sys/module/xxx/parameters <- permission
  cat /sys/module/battery/parameters/cache_time



  o  x -> x -> x
  o  x -> x
  o  x -> x -> x -> x
  o
  o

build_all_zonelists ~
pidhash_init



o hash node가 hlist_node **prev, *next로 되어 있는 까닭은?
  doubly linked list의 장점은 유지하면서 인터페이스가 간소해 진다.
  delete에서 비교문 한 번이 줄어든다.

o hash function

o unique_id로 fn을 전달해 xxx_fn으로 string을 저장하는 symbol을 만드는 기법.

sort라는 library 코드에서
  heapsort???



2013.08.03
----------
o hash node review
  memory allocation이 실패하면 절반씩 크기를 줄여 table을 생성한다.
o bit lock을 사용한 list. 첫번째 node가 list에 대한 lock bit를 next pointer의 LSB에 유지하고 있다.
  삭제 동작에서 두 번째 노드를 삭제할 때 이전 노드인 첫번째 노드의 lock bit가 그냥 덮어 씌여지지 않도록 처리한다.



2013.08.10
----------

map_lowmem                         : lowmem 영역에 대해 mapping table (page table)을 생성하는 함수
    for_each_memblock(memory, reg) : memblock의 memory type의 region 개수만큼 순회
        struct map_desc map

struct memblock
    memory   : 
    reserved : 예약된 영역. kernel 실행코드, 

arm_memblock_init





http://studyfoss.egloos.com/5444259
boot_cpu_init
    set_cpu_online
    set_cpu_active
    set_cpu_present
    set_cpu_possible




Cortex-A Series PG
  instruction cache : VIPT
  data cache        : PIPT

그런데 출력물은 다음과 같이 나온다.
CPU: PIPT / VIPT nonaliasing data cache, VIPT aliasing instruction cache

6차 책 p.192 에 나와 있음

cache aliasing : 서로 다른 가상 주소가 같은 물리 주소를 가리키는 문제





정리시작

start_kernel
    ...
    setup_arch(&command_line);
    ...
    parse_early_param();

    sort(&meminfo.bank, meminfo.nr_banks, sizeof(meminfo.bank[0]), meminfo_cmp, NULL);
    sanity_check_meminfo();
    arm_memblock_init(&meminfo, mdesc);

    paging_init(mdesc);



1. setup_arch() 에서
    ...
    init_mm.start_code = (unsigned long) _text;
    init_mm.end_code   = (unsigned long) _etext;
    init_mm.end_data   = (unsigned long) _edata;
    init_mm.brk    = (unsigned long) _end;
    ...


    init_mm은 전역 구조체로 아래와 같은 초기값을 가짐.
    _text, _etext, _edata, _end는 arch/arm/kernel/vmlinux.lds.S에 정의된 심볼.

struct mm_struct init_mm = {
    .mm_rb      = RB_ROOT,
    /** 20130216
     * swapper_pg_dir : 0x8000_4000
     * */
    .pgd        = swapper_pg_dir,
    .mm_users   = ATOMIC_INIT(2),
    .mm_count   = ATOMIC_INIT(1),
    .mmap_sem   = __RWSEM_INITIALIZER(init_mm.mmap_sem),
    .page_table_lock =  __SPIN_LOCK_UNLOCKED(init_mm.page_table_lock),
    .mmlist     = LIST_HEAD_INIT(init_mm.mmlist),
    INIT_MM_CONTEXT(init_mm)
};


2. arm_add_memory 함수에서 meminfo가 채워진다.

meminfo는 struct meminfo 타입의 전역 변수로, 메모리 초기화 함수에서 사용되는 설정 정보를 가지고 있다.
struct meminfo {
    int nr_banks;
    struct membank bank[NR_BANKS];
};


  arm_add_memory를 호출하는 곳은 parameter로 들어온 "mem"이 처리되는 곳과 ATAG_MEM이 처리되는 곳이다.

  * [참고] ATAG. http://www.simtec.co.uk/products/SWLINUX/files/booting_article.html
    ATAG_CORE, ATAG_MEM, ATAG_NONE 정보는 필수

  Q. ATAG_MEM으로 넘어온 경우와 early_param으로 들어온 경우 각각에 대해서 arm_add_memory가 불려지나?
  A. ATAG_MEM이 있다라도 early_param(mem=)이 지정되면 override된다. 그리고 mem=의 개수만큼 추가된다.



  * ATAG가 처리되는 곳
setup_arch
    setup_machine_tags
        parse_tags
            parse_tag
                t = &__tagtable_begin; t < &__tagtable_end; t++


  arch/arm/kernel/vmlinux.lds.S를 보면 해당 심볼이 나와 있다.
    .init.tagtable : {
        __tagtable_begin = .;
        *(.taglist.init)
        __tagtable_end = .;
    }

  __tagtable(ATAG_MEM, parse_tag_mem32); 처럼 __tagtable 매크로를 사용해 선언한
   구조체 데이터가 .taglist.init에 저장된다.

#define __tag __used __attribute__((__section__(".taglist.init")))
#define __tagtable(tag, fn) \
static const struct tagtable __tagtable_##fn __tag = { tag, fn }

    ...

  * mem= 부트 파라미터가 처리되는 곳
setup_arch
    parse_early_param
        ...
        parse_args



3. sanity_check_meminfo 함수의 동작

=================================================================================

    bank들을 순회하며 아래 조건이 성립하면 highmem을 설정
    if (bank->start > ULONG_MAX)
        highmem = 1;

    CONFIG_HIGHMEM일 경우 아래 경우도 체크
    if (__va(bank->start) >= vmalloc_min ||			/* vmalloc_min : (void *)(VMALLOC_END - (240 << 20) - VMALLOC_OFFSET); */
        __va(bank->start) < (void *)PAGE_OFFSET)	/* PAGE_OFFSET (VA) */
        highmem = 1;

    bank->highmem = highmem;

    if ((!bank->highmem) && (bank->start + bank->size > arm_lowmem_limit))
        arm_lowmem_limit = bank->start + bank->size;	/* bank의 끝 주소 중 가장 큰 값 */

    순회 끝난 뒤
    high_memory = __va(arm_lowmem_limit - 1) + 1;

=================================================================================

  CONFIG_HIGHMEM이 정의되지 않은 vexpress 환경에서 highmem은 0이고, 각 bank의 highmem에 저장된다.

  arm_lowmem_limit은 meminfo의 bank를 돌면서 bank 끝 주소 + 1한 값 중 가장 큰 값을 갖게 된다.

___________________________ from arch/arm/Kconfig _______________________________

config HIGHMEM                <- omap, exynos(5) 는 DEFINE해서 사용 (64bit에서는 사용할 필요가?)
    bool "High Memory Support"
    depends on MMU
    help    
      The address space of ARM processors is only 4 Gigabytes large
      and it has to accommodate user address space, kernel address 
      space as well as some memory mapped IO. That means that, if you
      have a large amount of physical memory and/or IO, not all of the
      memory can be "permanently mapped" by the kernel. The physical
      memory that is not permanently mapped is called "high memory".

      Depending on the selected kernel/user memory split, minimum 
      vmalloc space and actual amount of RAM, you may not need this
      option which should result in a slightly faster kernel. 

      If unsure, say n.

_________________________________________________________________________________



4. arm_memblock_init의 동작

    arm_memblock_init(&meminfo, mdesc);
        memblock_add             /* memblock의 memory region에 추가함 */
            memblock_add_region  /* 다양한 case에 대해 goto repeat 등을 사용해 memblock의 overlap되는 부분을 merge함 */
        memblock_reserve         /* 실행코드 영역 등을 memblock의 reserve로 등록 */

  * reserved로 잡히는 것들
    kernel text~bss까지
    정상적으로 지정된 inited (memory에 등록되어 있지 않은 주소는 사용하지 못함)
    swapper_pg_dir <- 80004000 ; 이 이름의 의미는?
        (swapper_pg_dir is the virtual address of the initial page table.)
    device tree (사용한다면)
    CONFIG_CMA
    ARCH reserved



VA                                 PA
-------------------------------------------------------------------
VMALLOC_END
  =0xff000000UL

VMALLOC_START
  =high_memory + VMALLOC_OFFSET(8*1024*1024)

high_memory  ....................  arm_lowmem_limit
  =__VA (arm_lowmem_limit-1) + 1


PAGE_OFFSET  ....................  PHYS_OFFSET
  =CONFIG_PAGE_OFFSET 0x80000000    __pv_phys_offset 0x60000000

MODULES_VADDR
  =PAGE_OFFSET - 16MB

TASK_SIZE
  =PAGE_OFFSET - 16MB

  * 세미나 시에 사진으로 대체할 예정
    Documentation/arm/Porting
    Documentation/arm/memory.txt



5. paging_init 분석 중

    build_mem_type_table();

    Q. writeback이 default인데, 왜 smp에서 WRITEALLOC으로 쓰는가?
    A. Snoop Controller가 다른 코어에서 write한 최신 값을 알아내도록 한다.

    * write alloc policy
      write 하려고 했는데 cache miss이면 cache에 일단 올려놓고 쓴다.
      A write-back cache uses write allocate, … from https://en.wikipedia.org/wiki/Cache_(computing)


  prepare_page_table();
    // 여기부터 다시 정리




MODULE_VADDR의 의미는?

arch/arm/include/asm/pgtable-2level.h
  PMD_SIZE     1 << PMD_SHIFT (21)
  PGD_SIZE     1 << PGDIR_SHIFT (21)

 * This leads to the page tables having the following layout:
 *
 *    pgd             pte
 * |        |
 * +--------+
 * |        |       +------------+ +0
 * +- - - - +       | Linux pt 0 |
 * |        |       +------------+ +1024
 * +--------+ +0    | Linux pt 1 |
 * |        |-----> +------------+ +2048
 * +- - - - + +4    |  h/w pt 0  |
 * |        |-----> +------------+ +3072
 * +--------+ +8    |  h/w pt 1  |
 * |        |       +------------+ +4096

PTRS_PER_PTE  - 512
PTRS_PER_PMD  - 1
PTRS_PER_PGD  - 2048

PMD가 2MB 단위…

31:21        20:12       11:0
pgd = pmd  |  ptr     |  offset
2048 entry   512entry











arch/arm/include/asm/memory.h 에서
/*
 * PAGE_OFFSET - the virtual address of the start of the kernel image
 * TASK_SIZE - the maximum size of a user space task.				; PAGE_OFFSET 아래에서 모듈이 사용할 공간만큼 제외
 * TASK_UNMAPPED_BASE - the lower boundary of the mmap VM area
 */
#define PAGE_OFFSET     UL(CONFIG_PAGE_OFFSET)
#define TASK_SIZE       (UL(CONFIG_PAGE_OFFSET) - UL(0x01000000))
#define TASK_UNMAPPED_BASE  (UL(CONFIG_PAGE_OFFSET) / 3)

#define MODULES_VADDR       (PAGE_OFFSET - 16*1024*1024)

/*
 * The highmem pkmap virtual space shares the end of the module area.
  */
#ifdef CONFIG_HIGHMEM
#define MODULES_END     (PAGE_OFFSET - PMD_SIZE)
#else
#define MODULES_END     (PAGE_OFFSET)
#endif



kernel/module.c
SYSCALL_DEFINE3(init_module, ...
	load_module
		layout_and_allocate
			/* Allocate and move to the final place */
			move_module
				module_alloc_update_bounds
					module_alloc
						__vmalloc_node_range (MODULES_VADDR ~ MODULES_END)




2013.08.17

highmem <- permanently mapping이 아닌 영역.
   arch/arm/Kconfig와 http://www.makelinux.net/ldd3/chp-15-sect-1 참고

Q. MODULE_VADDR(=PAGE_OFFSET - 16MB) 커널 모듈이 16MB이상이라면?
  insmod해서 module이 추가될 때 커널 코드에 전부 이 영역에만 올라가나?


memblock의 memory와 reserved.

MMU를 켜준 시점이 언제지? start_kernel 오기 전에 MMU가 켜진 상태.
  -> paging_init에서 page table을 변경했으면 flush



create_mapping은 page table을 채운다.
create_mapping 호출하는 부분
  - map_lowmem      ; 커널 lowmem 영역 (RAM이랑 1:1 mapping되는 영역)
  - devicemaps_init ; vector table, peripheral 영역에 대해 생성
  - iotable_init    ; 이것도 device에 대한 io table 생성… v2m


pgtable.h에서 include 하는 함수
  CONFIG_ARM_LPAE인 경우는 arch/arm/include/asm/pgtable-3level.h
  그렇지 않다면 (cortex-a9 vexpress는 여기 해당) arch/arm/include/asm/pgtable-2level.h
    * pgd와 pte layout과 설명이 되어 있음

page table에 채워주는 함수
set_top_pte
  set_pte_ext => cpu_set_pte_ext => __glue(CPU_NAME,_set_pte_ext) => cpu_v7_set_pte_ext

cpu_v7_set_pte_ext (arch/arm/mm/proc-v7-2level.S)
  Linux pt 한 개, h/w pt 한 개씩 채워줌




mmu.c에서 
pgd pud pmd pte
pgd=pud=pmd[2], pte

static struct mem_type mem_types[] = { … };


memblock_alloc
  memblock_reserve에도 넣어준다.


pte table에서

    *    pgd             pte
    * |        |
    * +--------+
    * |        |       +------------+ +0
    * +- - - - +       | Linux pt 0 |           <- 이건 뭐로 참조하나? 언제 또 쓰일 거냐?
    * |        |       +------------+ +1024
    * +--------+ +0    | Linux pt 1 |
    * |        |-----> +------------+ +2048
    * +- - - - + +4    |  h/w pt 0  |
    * |        |-----> +------------+ +3072
    * +--------+ +8    |  h/w pt 1  |
    * |        |       +------------+ +4096


Q. 1.8MB짜리는 1MB 섹션과 pte인가?
  -> alloc_init_section 에서
  // end가 떨어지지 않는 주소라면 else를 탄다.
  if (type->prot_sect && ((addr | end | phys) & ~SECTION_MASK) == 0) {
  } else {
  }

  type->prot_sect 출력해보면 70670



Q. kernel pte 참고하는 코드
arch/arm/include/asm/pgtable.h
#define pte_offset_kernel(pmd,addr) (pmd_page_vaddr(*(pmd)) + pte_index(addr))
pmd_page_vaddr

alloc_init_section
    alloc_init_pte
        early_pte_alloc
            pte_offset_kernel
            pte_offset_map
            pte_offset_map_lock

[참고] include/asm-generic/pgtable.h


*** arch/arm/include/asm/pgtable.h
  주석 단 것 중 PAGE_MASK 0xfffff000 이다.

*** arch/arm/include/asm/pgtable.h 에서
pmd_page_vaddr에 대한 주석을 정확히 달자. pte table의 시작 주소를 리턴하는 것이다.
pte_offset_kernel에 대한 주석을 정확히 달자.

*** pud_addr_end에 대한 주석 잘못 단 것 같은데?
  pgtable-nopud.h을 따라감 <- arch/arm/include/asm/pgtable.h에서 include.
    pgtable.h는 어디에서 include 하는데?
      proc-v7.S에서 include asm/pgtable.h














* 별도로 분석

arch/arm/kernel/vmlinux.lds.S 를 보면

#ifdef CONFIG_SMP_ON_UP
    .init.smpalt : {
        __smpalt_begin = .;
        *(.alt.smp.init)
        __smpalt_end = .;
    }
#endif

.config 파일을 보면
#
# Kernel Features
#
CONFIG_HAVE_SMP=y
CONFIG_SMP=y
CONFIG_SMP_ON_UP=y
CONFIG_ARM_CPU_TOPOLOGY=y

따라서 .init.smpalt 섹션이 포함된다.
생성된 vmlinux elf에서 .init.smpalt를 검색해 보면 instruction이 포함되어 있는 것을 알 수 있다.

$ arm-linux-gnueabihf-readelf -e vmlinux | grep smpalt
  [16] .init.smpalt      PROGBITS        804632dc 4632dc 005000 00   A  0   0  4
$ arm-linux-gnueabihf-objdump -d -j .init.smpalt vmlinux | more

vmlinux:     file format elf32-littlearm


Disassembly of section .init.smpalt:

804632dc <__smpalt_begin>:
804632dc:       80486b28        .word   0x80486b28
804632e0:       00000000        .word   0x00000000
804632e4:       804468c0        .word   0x804468c0
804632e8:       e320f000        nop     {0}
804632ec:       804480ec        .word   0x804480ec
804632f0:       e320f000        nop     {0}
804632f4:       80448108        .word   0x80448108
804632f8:       e320f000        nop     {0}
804632fc:       80448120        .word   0x80448120
80463300:       e320f000        nop     {0}

…


위 섹션에 포함시키는 매크로는 arch/arm/include/asm/assembler.h에 들어가 있다.

#ifdef CONFIG_SMP
#define ALT_SMP(instr...)                   \
9998:   instr
/*
 * Note: if you get assembler errors from ALT_UP() when building with
 * CONFIG_THUMB2_KERNEL, you almost certainly need to use
 * ALT_SMP( W(instr) ... )
 */
#define ALT_UP(instr...)                    \
    .pushsection ".alt.smp.init", "a"           ;\
    .long   9998b                       ;\
9997:   instr                           ;\
    .if . - 9997b != 4                  ;\
        .error "ALT_UP() content must assemble to exactly 4 bytes";\
    .endif                          ;\
    .popsection

…

이 섹션에 대해 처리하는 코드는 arch/arm/kernel/head.S에 들어 있다.

#ifdef CONFIG_SMP_ON_UP
    bl  __fixup_smp
#endif

MPDIR 레지스터를 읽어 현재 smp 여부를 판단



-------------------------------
arch/arm/kernel/head.S 를 보면
-------------------------------
    .align
1:  .word   .
    .word   __smpalt_begin
    .word   __smpalt_end

/** 20130518
    smp_on_up
**/
    .pushsection .data
    .globl  smp_on_up
smp_on_up:
    ALT_SMP(.long   1)
    ALT_UP(.long    0)
    .popsection
#endif
-------------------------------

$ vi System.map
smp_on_up search.
또는
$ arm-linux-gnueabihf-objdump -dslx vmlinux
80486b28 g       .data  00000000 smp_on_up

$ arm-linux-gnueabihf-objdump -Dslx -j .data vmlinux
 80486b20 68932980 a4143480 01000000 00000000  h.)...4.........
값을 확인해 보면 01임.

(qemu로 돌린 뒤 ddd로 붙여서 print smp_on_up 하면 바로 1 출력됨)



위 정보를 보고는 잘 모르겠고, boot 로그 찍힌 것 보면
-------------------------------
CPU0: thread -1, cpu 0, socket 0, mpidr 80000000
smp_twd: clock not found: -2
Calibrating local timer... 97.32MHz.
hw perfevents: enabled with ARMv7 Cortex-A9 PMU driver, 1 counters available
Setting up static identity map for 0x606d9980 - 0x606d99d8
CPU1: Booted secondary processor
CPU1: thread -1, cpu 1, socket 0, mpidr 80000001
CPU1: Unknown IPI message 0x0
CPU2: Booted secondary processor
CPU2: thread -1, cpu 2, socket 0, mpidr 80000002
CPU2: Unknown IPI message 0x0
CPU3: Booted secondary processor
CPU3: thread -1, cpu 3, socket 0, mpidr 80000003
CPU3: Unknown IPI message 0x0
Brought up 4 CPUs
SMP: Total of 4 processors activated (1216.10 BogoMIPS).
-------------------------------

head.S 를 다시 보면
-------------------------------
#ifdef CONFIG_SMP_ON_UP
    __INIT
__fixup_smp:
    and r3, r9, #0x000f0000 @ architecture version
    teq r3, #0x000f0000     @ CPU ID supported?
    bne __fixup_smp_on_up   @ no, assume UP

    bic r3, r9, #0x00ff0000
    bic r3, r3, #0x0000000f @ mask 0xff00fff0
    mov r4, #0x41000000
    orr r4, r4, #0x0000b000
    orr r4, r4, #0x00000020 @ val 0x4100b020
    teq r3, r4          @ ARM 11MPCore?
    moveq   pc, lr          @ yes, assume SMP

    mrc p15, 0, r0, c0, c0, 5   @ read MPIDR
    and r0, r0, #0xc0000000 @ multiprocessing extensions and
    teq r0, #0x80000000     @ not part of a uniprocessor system?
    moveq   pc, lr          @ yes, assume SMP
-------------------------------

MPIDR에서 읽은 값의 최상위 2비트를 비교해 10이면 SMP라 판단하고 바로 리턴.
그렇지 않다면 아래의 __fixup_smp_on_up 계속 수행.

따라서 바로 리턴됨.

[참고] exynos 4412
http://com.odroid.com/sigong/blog/blog_list.php?bid=131












2013.08.24

L1 DOMAIN 설정에 따라 L2의 AP의 역할이 달라진다.
MANAGER
CLIENT - L2의 AP 속성 사용

kmap_init

PKMAP의 용도는?
PKMAP_BASE  PAGE_OFFSET-1   Permanent kernel mappings


CONFIG_HIGHMEM
  -> That means that, if you have a large amount of physical memory and/or IO, not all of the memory can be "permanently mapped" by the kernel

page table
  virtual address -> physical address로 mapping 정보를 보유


init_bootmem_node
  init_bootmem_core
    link_bootmem















2013.08.31

mem_init
  : 주석에 따르면 mem_map의 free area를 mark하고 얼마나 메모리가 남아 있는지 알려준다고 한다.
    mem_map은 struct page *로, NODE_DATA(0)->node_mem_map가 대입된다.

    alloc_node_mem_map에서 pfn 크기만큼 메모리를 할당받아 map에 저장하고, 그 값을 node_mem_map에 넣는다.

bdata_list
  : bdata들로 이루어진 리스트. init_bootmem_core에서 link함.


bdata->node_bootmem_map
  : init_bootmem_core에서 
    bdata->node_bootmem_map = phys_to_virt(PFN_PHYS(mapstart));
      mapstart는 pfn where the bitmap is to be placed.

  사용 중일 경우 __reserve로 1로 표시해줌


bootmem_data_t *bdata

/*
 * node_bootmem_map is a map pointer - the bits represent all physical
 * memory pages (including holes) on the node.
 */
typedef struct bootmem_data {
    /** 20130420
     * node_min_pfn  : 노드의 물리 메모리의 시작 주소에 대한 pfn
     * node_low_pfn  : 노드의 물리 메모리의(lowmem) 끝 주소에 대한 pfn
     * node_bootmem_map : bitmap이 위치한 virtual memory 주소
     * last_end_off  : page frame 관리를 위한 struct page 들이 사용 중인 공간의
     *                 마지막 physical offset. (from node_min_pfn)
     * hint_idx      : PFN_UP(last_end_off)
     **/
    unsigned long node_min_pfn;
    unsigned long node_low_pfn;
    void *node_bootmem_map;
    unsigned long last_end_off;
    unsigned long hint_idx;
    struct list_head list;
} bootmem_data_t;




free_all_bootmem_core 에서
===========================
start = bdata->node_min_pfn;
map = bdata->node_bootmem_map;
order = ilog2 (BITS_PER_LONG)
...
__free_pages_bootmem(pfn_to_page(start), order);

struct page에서 _count와 _mapcount의 의미는?
  _count는 해당 페이지에 대한 reference count.

    o _count 필드는 페이지의 사용횟수, 즉 해당 페이지에 대한 참조가 얼마나 되는지를 저장한다.
      현재 page_count는 _count를 읽어 바로 리턴한다.
물론 페이지가 사용중이라면 양의 정수값을 리턴한다. 페이지는 페이지 캐시에 의해 사용되거나(이 경우 mapping 필드는 이 페이지와 연관된 address_space 객체를 가리킨다.), 고유 데이터(private 필드가 가리키는)로, 혹은 프로세스의 페이지 테이블 안에 위치하는 매핑으로 사용된다.
    http://hooneyo.tistory.com/entry/%EB%A9%94%EB%AA%A8%EB%A6%AC-%EA%B4%80%EB%A6%AC

    o _count is a usage count indicating the number of references to this page in the kernel. When its value reaches 0, the kernel knows that the page instance is not currently in use and can therefore be removed. If its value is greater than 0, the instance should on no account be removed from memory. If you are not familiar with reference counters, you should consult Appendix C for further information.


  _mapcount는
    o _mapcount indicates at how many points the page is shared. The original value of the counter is −1. It is assigned the value 0 when the page is inserted in the reverse mapping data structures and is incremented by 1 for each additional user. This enables the kernel to check quickly how many users are using the page in addition to the owner.
    o _mapcount indicates how many entries in the page table point to the page.
      페이지 테이블의 entry들이 page를 얼마나 많이 참조하는지 카운팅


struct page의 flags에는 section, nid, zone 정보가 기록된다.

struct per_cpu_pages *pcp;

hot-n-cold-page
http://lwn.net/Articles/14768/


pageblock : page를 묶어서 덩어리로 관리 (왜 1024 단위로 관리를 할까?). 1024개 중 첫번째 page에 속성을 정의.

get_pageblock_bitmap의 동작
  zone->pageblock_flags를 반환. zone마다 구성된다.
  pageblock_flags는 setup_usemap에서 usemapsize만큼 할당받아 저장한 bitmap이다.
  usemapsize는 zonesize에 해당하는 pageblock을 비트맵으로 표현할때 필요한 바이트 단위 크기를 저장한다.
    pageblock_order는 (11-1)로, zonesize를 나눌 때 쓰인다.

memmap_init_zone 에서
  PFN이 1024의 배수인 page에 대해서 migrate type을 MIGRATE_MOVABLE 설정

set_pageblock_flags_group(page, type, PB_migrate, PB_migrate_end) <- 1024개 중 첫번째 page.
  PB_migrate ~ PB_migrate_end
  NR_PAGEBLOCK_BITS는 3.


arm_bootmem_free에서
zone_size[0] = max_low - min; <- 첫 pfn과 마지막 pfn의 차. 결국 page frame 수.
zone_spanned_pages_in_node이 setup_usemap의 3번째 인자로 넘어감.

usemapsize = pfn 수 >> order 하고, NR_PAGEBLOCK_BITS (3)을 한 값.
이 값을 다시 unsigned long 단위로 올리고 / 8 한(바이트 단위) 값이 usemap_size.
  (migrate type이 3개 필요하다)

usemapsize는 setup_usemap에서 bootmem_alloc 할 때 사용된다.


다음 변수는 호출되는 함수마다 0으로 설정???
zone->all_unreclaimable = 0;
zone->pages_scanned = 0;



zone->pageset에는 percpu 변수 boot_pageset의 주소를 저장.


free_all_bootmem
free_all_bootmem_core
__free_pages_bootmem
__free_pages

free_hot_cold_page     <- percpu 변수 pcp리스트에 달아준다. 너무 많이 달려 있으면 buddy로 지정된 bulk에 지정된 개수만큼 해제. (migrate type별 리스트의 앞 부분이 hot, 뒷 부분이 cold)
__free_pages_ok

free_pcppages_bulk
__mod_zone_page_state <- 보는 중


struct per_cpu_pageset {
  ...
  vm_stat_diff[NR_VM_ZONE_STAT_ITEMS]; <--- 무엇?
}


page : ANONYMOUS page

vm_event_states 역시 pcpu 변수.


__free_pages 함수 현재 skip.

free_all_bootmem_core 의 동작을 보면 bootmem에서 해제했을 경우
bitmap에서는 사용 중이지 않지만, struct page 를 관리하는 곳에서는 여전히 표시가 되어 있지 않기 때문에
__free_pages_bootmem으로 해제.

20130831 : mem_init: free_all_bootmem 완료











================================================================
NOTIFIER CHAIN
================================================================

	0) callback function을 우선순위에 따라 리스트로 등록해두고,
	  이벤트가 발생하면 등록된 callback 함수들을 호출하는 매커니즘
	1) struct notifier_block을 선언한다.
	2) notifier_block을 등록한다.
	3) 등록/호출
	  * register 함수 : notifier_chain_register
		notifier head를 따라가 priority순으로 정렬된 위치에 notifier_block을 달아준다.
		notifier chain은 별도의 head를 둔 싱글 리스트이며, 리스트는 RCU-protected pointer로 관리된다.
	  * unregister 함수 : notifier_chain_unregister
	  * call 함수 : notifier_call_chain

	4) 보통 전역변수로 notifier_chain *head를  선언하고, 독자적인 함수로 등록한다.
		등록 : register_cpu_notifier
		호출 : cpu_notify
		cpu_chain이라는 notifier head에 notifier_block을 등록한다.

		notifier head는 다음과 같이 선언한다.
		static RAW_NOTIFIER_HEAD(cpu_chain);

		RAW_NOTIFIER_HEAD는 구조체 변수를 선언하고, 멤버인 .head를 초기화 하는 매크로이다.

		  #define RAW_NOTIFIER_HEAD(name)                 \
		      struct raw_notifier_head name =             \
		          RAW_NOTIFIER_INIT(name)

		  struct raw_notifier_head {
		      struct notifier_block __rcu *head;
		  };



	struct notifier_block
		int (*notifier_call)()
		struct notifier_block __rcu *next;
		int priority;

	head : type에 따라 각각 다른 head와 api가 존재한다.
		위치: kernel/notifier.c

		struct atomic_notifier_head   : spinlock을 포함하는 atomic 버전
		struct blocking_notifier_head : rwsem을 포함하는 blocking 버전
		struct raw_notifier_head      : 특별한 기능을 포함하지 않는 raw 버전
		struct srcu_notifier_head     : sleeping rcu을 포함하는 srcu 버전
























================================================================
iommu
================================================================

drivers/iommu 아래에 들어 있는 것도 있고,
arch/arm/mach-XXX/devices-iommu.c 처럼 정이되어 있기도 하며,
arch/arm/mm/dma-mapping.c 에도 관련 함수들이 위치해 있다.

무엇?
  - DMA 사용이 가능한 I/O 버스와 주기억장치를 연결하는 메모리 관리 장치 (MMU).
  - system MMU가 CPU에서 메모리를 접근할 때 가상 주소를 물리주소로 변환해 주는 것처럼,
    IOMMU 역시 가상 주소(device addresses or I/O addresses)를 물리주소로 변환한다.
    물론 memory protection에 대한 개념도 포함한다.
  - 주소 폭이 작은 버스일 때는 IOMMU를 사용해 메모리 어디에 있어도 접근 가능하다
    (그렇지 않다면 주소로 표현할 수 있는 메모리 공간으로 복사해야 한다 - 확인 필요한 내용)

  이렇다면 궁금증이 생기는데,
    IOMMU와 MMU가 같은 메모리를 가리키면 문제의 소지가 있지 않나?
    IOMMU table은 언제 만드나?


IOMMU의 장점
  1. 넓은 영역을 연속적인 물리 메모리 할당 없이 할당 가능하다.
  2. 디바이스의 비정상적인(자신이 할당 받은 영역 외) 메모리 read/write 제한이 가능하다.
  3. 가상화에서 guest os가 안정적으로 하드웨어에 대한 직접 접근을 할 수 있다.


어떻게 사용? (인터페이스 위주)
  dma 인터페이스를 통해 접근. init_iommu는 subsyscall로 호출
  arch/arm/mm/dma-mapping.c


================================================================
ioremap
================================================================




알아볼 것

DMA
KERNEL ARM DMA API



max_low_pfn


end  = pfn_to_page(pfn2 - 1) + 1;
  <- 이런 식으로 하는 이유는 연속적이지 않을 경우


Documentation/cgroups/cpusets.txt

seqlock
  seqcount

cpu_relax ()
  ARCH 6에서는   smp_mb()
  그 외 (7 포함)   barrier() ; 최적화 barrier
    (그냥 memory)









2013.09.07
seqlock's concept
  o 보호자원이 작고, 간단하고 접근이 잦을 때, 그리고 쓰기 접근이 드물지만 빨라야 할 때
  o 읽기 스레드가 스스로 쓰기 스레드와 충돌을 확인, 충돌이 발생하면 접근을 다시 실행
  o 포인터가 있는 자료 구조체의 접근에는 적합하지 않다.

  - read  : 길고 잦은 작업
  - write : 짧고 드문 작업

  do {
    seq = read_seqbegin (&lock2);
  } while (read_seqretry (&lock2, seq));


__alloc_pages_nodemask  ; zoned buddy allocator 의 핵심 (seqlock read)
  get_mems_allowed ; read_seqcount_begin 
  put_mems_allowed ; read_seqcount_retry



-------------------------------------------------------
__free_pages에서
  order == 0이면
    free_hot_cold_page 호출. 버디로 바로 반환 안 하고 pcp에 추가. watermark 이상일 때만 free.
  아니면
    __free_pages_ok 호출.


최종적으로 __free_one_page

buddy system
  Page's order is recorded in page_private(page) field.



- zonelist와 zoneref의 관계를 그림으로 그려보자.














2013.09.14

zlc : zone list cache

cpu_set_zone_allowed_softwall
cpu_set_zone_allowed_hardwall

cpuset : Cpusets provide a mechanism for assigning a set of CPUs and Memory Nodes to a set of tasks.

  softwall
  hardwall  <- GFP_HARDWALL


zone의 vm_stat[…] 각각은?
page가 reclaimable 이라고 함은?
      nr_swap_pages
      anon ; file mapping이 아닌 것

zone dirty_balance_reserve의 용도는?


global vmstat, zone vmstat 증감은 동시에 이뤄지나?


enum zone_stat_item <- 각각의 의미는?
cat /proc/meminfo



zone_watermark_ok 에서 왜 각 order를 순회하며 검사할까?
    return __zone_watermark_ok(z, order, mark, classzone_idx, alloc_flags,
                zone_page_state(z, NR_FREE_PAGES));

  - zone의 free page가 모두 하위 order에 몰려 있다면, free page가 많다 해도 상위 order 요청을 처리할 수 없다.


    넘어온 값
    mark = zone->watermark[alloc_flags & ALLOC_WMARK_MASK];
    zone_page_state : zone의 NR_FREE_PAGES 개수를 얻어 온다.
    min = mark;


    long lowmem_reserve = z->lowmem_reserve[classzone_idx];
                                      // 선호하는 zone의 index로 lowmem_reserve를 가져온다.
    int o;

    free_pages -= (1 << order) - 1;   // free_pages는 현재 zone의 사용 가능 pages. 

    if (alloc_flags & ALLOC_HIGH)
        min -= min / 2;
    if (alloc_flags & ALLOC_HARDER)
        min -= min / 4;

    if (free_pages <= min + lowmem_reserve)   // zone 전체에 필요한 최소값 검사
        return false;

    for (o = 0; o < order; o++) {
        /* At the next order, this order's pages become unavailable */
        free_pages -= z->free_area[o].nr_free << o;

        /* Require fewer higher order pages to be free */
        min >>= 1;

        if (free_pages <= min)
            return false;
    }
    return true;











lazy buddy allocator
  ; 빈번한 메모리 할당과 해제시에 loop을 돌며 allocation과 merge를 반복하게 되는데, 이 오버헤드를 줄이고자
    __free_pages시에 바로 merge를 하지 않고, watermark 이하로 떨어졌을 때 수행한다.

2013.09.21
  HUGEPAGE
    arm에서는 lpae 지원을 위해 추가됨.

  http://lwn.net/Articles/478097/


ARMv7 Cortex-A15부터 추가됨
  Cortex-A Series PG
  Cortex-A15 TRM

ID_MMFR0 : VMSA support


LPAE : 40bit address space
[31:30][29:22][21:13]
4      512    512
1G     2MB    

변경된 source ; http://lwn.net/Articles/441989/
CONFIG_ARM_LPAE
ex) #include "proc-v7-3level.S"



arch/arm/mm/proc-v7.S
__v7_setup

arch/arm/kernel/head.S
__enable_mmu


----------------------------------------------------------------------------------


__init 으로 별도의 섹션으로 두었던 영역의 메모리 해제

kernel_init
    init_post
        free_initmem
            poison_init_mem
            free_area   <- 9월 7일에 분석한 함수

2013.09.28
spin_lock, spin_unlock


slab
  할당/해제를 빠르게 하기 위한 목적으로 cpu당 그리고 노드 당 별도의 캐시 등을 유시한다.
  그러다 보니 시스템의 규모가 커질수록 슬랩 할당자 자체를 위한 메타 데이터가 커지는 문제점이 존재한다.
  또한 캐시 내의 각 슬랩은 자신에게 할당된 공간 내에 별도의 메타데이터를 유지하는데 이 역시 성능저하의 원인이 된다.

  이러한 문제점을 해결하기 위해 등장한 것이 slub 할당자이다. slub 할당자는 각 슬랩에 별도의 메타데이터를 유지하지 않는다.
  대신 페이지 별로 할당되는 page 구조체에 freelist, inuse, offset 필드를 이용하여 이들을 매우 '단순'하게 관리한다.
  또한 할당 시에는 단지 해당 슬랩의 락만을 획득하면 되므로 성능향상 역시 도모하고 있다.


might_sleep   <- memory 할당 받아 올 때도 
  if (should_resched())
    __cond_resched
      __schedule

zonelist ;
  node에 상관 없이 전체 global한 zone 정보를 가지고 있는 자료구조.
build_zonelists에서 채워줌


#define high_wmark_pages(z) (z->watermark[WMARK_HIGH])

vm_total_pages = high watermark 초과분
  page_group_by_mobility_disabled


http://www.linux-arm.org/LinuxKernel/ARMKernelTrees
http://kernelnewbies.org/Linux_2.6

http://git.kernel.org/cgit/linux/kernel/git/stable/linux-stable.git





----------------------------------------------------------------------------------

- page : virtual memory에서 물리 메모리를 관리하는 최소 단위. MMU에 의해 관리되는 최소단위이기도 함.
  struct page 하나가 page에 대한 정보를 담고 있음
- struct page가 정의된 곳 :  include/linux/mm_types.h
  struct page {
    unsigned long flags;
    atomic_t _count;
  };
  flags
    - page 상태 (dirty, lock 여부 등)를 표현함
    - 관련 매크로가 정의된 곳 : include/linux/page-flags.h
  _count
    - usage count를 저장하는데 쓰임.
    - 관련 함수들이 정의된 곳 : include/linux/mm.h



2013.10.05

추가로 공부할 것
- HugeTLB
- CompoundPage

page의 _mapcount
	_mapcount is the number of page-table entries pointing to the page.
	_count is a general reference count.

----------------------------------------------------------------------------------

2013.10.12
mm_init
    kmem_cache_init
        여기서 __get_free_pages를 불렀는데, 따라가면 buddy로부터 메모리를 할당받는 부분이다.

prep_new_page부터.
pagefault_disable은 inc_preempt_count를 하고, barrier.
   선점불가로 만들어 주는 것과 page fault의 관계는?
     page fault와 같은 exception도 user context (interrupt context의 반대)로 볼 수 있다.
     왜냐면 이 때 커널은 current를 access하기 때문이다.
   page fault 발생시 handler가 실행되는 과정은?


	get_page_from_freelist
		buffered_rmqueue
			prep_new_page





==================================================================================

	* kmap (arch/arm/mm/highmem.c)

	kmap/kunmap은 highmem 페이지들을 커널의 virtual address space에 맵핑/해제할 때 사용된다.
	커널에 있어서의 관심사항이다. 유저스페이스의 프로세스에게는 highmem이든 normal page든 page table을 거쳐가기 때문이다.
		- from ‘Professional Linux Kernel Architecture’

 	pages_alloc 등을 통해 페이지프레임을 얻어와 가상 주소를 kmap을 호출해 
		사용방법 vaddr = kmap(page_ptr)
		http://kldp.org/node/137435


	매핑함수

	kmap			; 
		- kmap_high	; page에 대한 VA가 존재하면 바로 리턴, 없으면 map_new_virtual을 호출해 리턴.
				  새로 매핑이 불가능할 경우 sleep하므로 interrupt context에서 사용할 수 없다.
			- map_new_virtual
				- set_pte_at (pkmap_page_table에 매핑. pkmap_page_table은 kmap_init에서 할당해둠)
					- set_pte_ext
	kmap_atomic		; interrupt context에서 사용 가능 - sleep 하지 않다.
		- set_top_pte (Fixmap address)


	조회 함수

	kmap_high_get		; 페이지 포인터를 받아 high memory에 맵핑 되어 있으면 VA를 리턴하고, 아니면 NULL을 리턴한다.




	관련문서
		kmap_atomic
		Good SMP scalability can be obtained by using kmap_atomic(), which is lockless. 
		http://linux-mm.org/HighMemory

		Understanding the Linux Kernel 8.1.6 Kernel Mappings of High-Memory Page Frames
		Documentation/arm/memory.txt
		Documentation/vm/highmem.txt

==================================================================================








	


  kmap_init
    PKMAP_BASE에 pte table을 생성해 넣는다.
  kmap
    kmap_high  <- kmap_atomic에서는 왜 안 부를까? kmap_high는 sleepable이기 때문이다.
      vaddr = page_address (page)    ; struct page_address_map에서 찾아서 리턴. 만들어 주는 부분은?
      if (!vaddr)
        map_new_virtual
  

kmap_init
	/* PKMAP_BASE 영역에 해당하는 pmd entry에, pte table을 생성해 주소를 지정한다 */
    pkmap_page_table = early_pte_alloc(pmd_off_k(PKMAP_BASE),
        PKMAP_BASE, _PAGE_KERNEL_TABLE);

    PKMAP_BASE는 kernel 영역 시작주소 - PMD(2MB).

  * early_pte_alloc
    pmd_off_k (PKMAP_BASE) : PKMAP_BASE가 가리키는 주소에 해당하는 pmd의 위치 (l1 table)
    PKMAP_BASE             : 리턴하는 주소는 pte table 중에서 PKMAP_BASE를 가리키는 pte entry의 주소
    _PAGE_KERNEL_TABLE     : pre entry의 나머지 속성 주소

    1. pte table을 위한 공간을 할당 받는다.
    2. pmdp가 가리키는 pmd entry에 pte table의 주소와 속성을 채운다.
    	리턴하는 주소는 pmdp가 가리키는 곳에서 addr에 해당하는 [[[pte entry의 주소]]].

----------------------------------------------------------------------------------

2013.10.19

o 용도
mmap, kmap_atomic 모두 high memory[VA]를 물리 메모리에 mapping 시키기 위해 사용.
페이지프레임 할당은 되어 있는 상태여야 함.

o lock
kmap :  전역 lock을 사용. 전역 잠금을 사용하므로 SMP 시스템에서는 병목 현상이 일어날 수 있음.
kmap_atomic : 전역 lock을 사용하지 않음. cpu 종속적인 고정된 주소에 매핑.

o lock에 의한 차이점
kmap :  스케쥴링 되어 다른 cpu에 할당되어도 안전함.
kmap_atomic : 같은 cpu에서 동작하는 다른 프로세스가 같은 주소를 필요로 한다면 매핑을 사용할 수 없음. 따라서 스케쥴 되면 안 됨.

o 사용 가능한 곳
kmap :  인터럽트 핸들러에서 사용 불가
kmap_atomic : 인터럽트에서 사용 가능.


[출처] http://slgi97.egloos.com/10973585

-- Find the page of interest. --
 struct page *page = find_get_page(mapping, offset);
 -- Gain access to the contents of that page. --
 void *vaddr = kmap_atomic(page);
 -- Do something to the contents of that page. --
 memset(vaddr, 0, PAGE_SIZE);
 -- Unmap that page. --
 kunmap_atomic(vaddr);
 
여러개를 사용할때 주의사항

 vaddr1 = kmap_atomic(page1);
 vaddr2 = kmap_atomic(page2);
 memcpy(vaddr1, vaddr2, PAGE_SIZE);
 kunmap_atomic(vaddr2);
 kunmap_atomic(vaddr1);





http://verimuch.tistory.com/96
preempt_disable() preempt_count는 1 증가
preempt_enable()  preempt_count는 1 감소




kmap_atomic
  preemption_disable

  preemption_enable
kunmap_atomic



kmap_atomic 분석 중…

memory.txt를 보면
fff00000 fffdffff     fixmap 영역. fix_to_virt() 에 의해 리턴되는 주소가 이 영역이다.
   1M - 128K = 896K

physical address에 상관 없이 virtual address를 고정하는 것을 fixmap이라 한다.
#define __fix_to_virt(x)    (FIXADDR_START + ((x) << PAGE_SHIFT))
vaddr = __fix_to_virt(FIX_KMAP_BEGIN + idx);

/* vaddr에 해당하는 top_pte 주소에 mk_pte(page, kmap_prot)를 써주고, tlb flush */
set_top_pte(vaddr, mk_pte(page, kmap_prot));

pgd_offset_k    <- pgd에서 addr을 index로 변환해 해당 pgd entry의 주소를 리턴.



  VA              PA
 +--------+     +--------+
 |        |     |        |
 |        |     |        |
 |        |     |        |
 +--------+     +--------+

pgd -> pud -> pmd -> pte를 거쳐 변환되는데, virt가 들어왔을 때 어떤 값에서 찾아야 하는지 특정 entry를 찾는다.


top_pmd라는 이름을 붙이는 이유가 무엇일까?
  0xffff0000 : reset vector의 시작 주소.
  이 주소 범위를 포함하는 pmd 주소가 top_pmd이다.

top_pmd = pmd_off_k(0xffff0000);     /* The pmd table for the upper-most set of pages. */

xxx_off_k는 pmd, pte table에서 address 변환 값을 갖고 있는 entry의 주소를 리턴한다.



set_top_pte는 top_pmd에서 vaddr에 대한 pte entry의 주소를 찾고, 그곳에 pte 값을 써준다.
  (fixmap 주소와 같은 pmd에 들어 있어야 하나?)

set_top_pte(va, pte) {
    /* top_pmd가 가리키는 pmd(high vector table을 포함하는 pmd entry의 주소)에서 va에 대한 pte entry의 주소를 리턴한다 */
    pte_t *ptep = pte_offset_kernel(top_pmd, va);
    set_pte_ext(ptep, pte, 0);
    local_flush_tlb_kernel_page(va);
}

set_top_pte는 kmap_atomic의 끝에서도 호출.
vaddr = __fix_to_virt(FIX_KMAP_BEGIN + idx); 로 0xfff00000UL에서 cpu별, type별 값을 idx로 삼아 특정 주소를 받아온다. 
set_top_pte(vaddr, mk_pte(page, kmap_prot));



#define pte_index(addr)     (((addr) >> PAGE_SHIFT) & (PTRS_PER_PTE - 1))

devicemaps_init() 에서 vectors …









Documentation/cachetlb.txt
  tlb : VA -> PA 주소 변환에 대한 cache. software page table로부터 얻어진다.
        page table이 변경되었다면, TLB cache 역시 오래된 cache 정보를 갖고 있을 것이다.
        따라서 page table 변경이 발생하면, 커널은 page table 변경 뒤 사용할 몇 가지 flush 함수를 제공한다.

1) void flush_tlb_all(void)
2) void flush_tlb_mm(struct mm_struct *mm)
3) void flush_tlb_range(struct vm_area_struct *vma,
            unsigned long start, unsigned long end)
4) void flush_tlb_page(struct vm_area_struct *vma, unsigned long addr)
5) void update_mmu_cache(struct vm_area_struct *vma,
             unsigned long address, pte_t *ptep)
6) void tlb_migrate_finish(struct mm_struct *mm)


tlb flush 함수를 직접 부르기도 하고, arch/arm/include/asm/tlb.h 인터페이스를 통해 호출하기도 한다.

* tlb flush 공통 인터페이스
    arch/arm/include/asm/tlbflush.h
* 실제 호출되는 ARMv7용 함수
    arch/arm/mm/tlb-v7.S

* cache flush 공통 인터페이스
    arch/arm/include/asm/cacheflush.h
* 실제 호출되는 ARMv7용 함수
    arch/arm/mm/cache-v7.S







2013.10.26

kmap_atomic() 정리부터 시작.

/* va에 해당하는 top_pte 주소에 pte를 써주고, tlb flush 하는 함수 */
static inline void set_top_pte(unsigned long va, pte_t pte)
    /* top_pmd(pmd entry 주소)를 따라가 va에 대한 pte 주소를 가져온다 */
    pte_t *ptep = pte_offset_kernel(top_pmd, va);
    /* ptep에 넘어온 pte 값을 써준다 */
    set_pte_ext(ptep, pte, 0);
    /* pte를 변경했으므로 tlb를 flush 한다 */
    local_flush_tlb_kernel_page(va);




hash 함수
struct hlist_head
struct hlist_node





arch/arm/kernel/smp_tlb.c
tlb_ops_need_broadcast … 왜?





dmb()의 경우
CONFIG_SMP면 dmb(), (v6까지는 co-ops)
그렇지 않으면 compiler barrier로 치환된다.
arch/arm/include/asm/barrier.h

dmb
dsb
isb


* barrier 설명
http://events.linuxfoundation.org/sites/events/files/slides/weak-to-weedy.pdf

* dsb_sev()에 대한 설명 및 패치
https://lists.ubuntu.com/archives/kernel-team/2014-March/040628.html
	<barrier>	/* dmb */
	<unlock>
	<barrier>	/* dsb */
	<sev>





2013.11.02

현재 위치
start_kernel
 mm_init
  kmem_cache_init /* slub */
    __get_free_pages         <- 현재 여기에서 안드로메다로...




kmap
  kmap_high
    map_new_virtual ; 분석


MULTI_TLB


mm/proc-v7.S:   __v7_proc __v7_ca9mp_setup
ddd로 확인해 보면,
tlb   v7wbi_tlb_fns
user  v6_user_fns
cache v7_cache_fns
  _cache_fns arch/arm/mm/proc-macros.S
  v7_flush_icache_all




2013.11.09

linux에서 관리하는 속성의 의미는?
L_PTE_PRESENT
L_PTE_USER

set_pte_at 보는 중…
  set_pte_ext

CPU: PIPT / VIPT nonaliasing data cache, VIPT aliasing instruction cache

struct page 의 멤버
  struct address_space *mapping ; address_space는 무엇? 

https://kldp.org/node/122482

PG_swapcache
  swapper_space ; 물리 메모리가 부족할 경우 swap
Basically, an address space object is a kernel object for the purpose to manage various kinds of page cache

page_mapping


set_bit -> _set_bit 호출
__setbit -> __set_bit 호출 (non-atomic 버전)


flush_pfn_alias (cache_colour)
Enhanced cache control operations using MCRR
Clean and invalidate data cache range
mcrr   p15, 0, %1, %0, c14
MCRR ARM 명령어는 ARMv6 이상과 ARMv5의 E 변형에서 사용할 수 있습니다.


PoC : Coherency
PoU : Unification

IS : Inner shareable <-> Outer shareable

lock_kmap()    <- 왜 irq 상태를 저장하지 않는가? interrupt routine 에서 사용하지 않을 것이므로?
unlock_kmap()

page_address_slot()
  page_slot()       ; struct page에 대한 hash table의 슬롯을 가져온다.
    page_address_htable[hash_ptr(page, PA_HASH_ORDER];
   // 1 << PA_HASH_ORDER 개의 slot으로 이뤄짐.
   // page_address_slot은 lock과 list_head로 구성된다. <- 각각에 lock을 거는 것인지?
   // 이 슬롯은 page_address_map의 list에 달릴 수 있다.


초기 상태 : page_address_init() 에서 page_address_pool 에 등록

set_page_address
// add
  pool에서 map을 제거, mapping 정보를 채워 hash table의 해당 slot list에 추가
// remove
  hash table 의 해당 slot list에서 찾아 제거, pool의 끝에 추가











2013.11.16

compound page   <- prep_compound_page 참고
[PG_head][PG_tail][PG_tail]…[PG_tail]
          _count=0 _count=0  _count=0

set_page_private(page, 0) <- private 필드의 용도???
set_page_private(page, mt) <- pcp로 관리되는 page의 private에는 migratetype을 저장한다.
  (buddy인 경우 order?)


balance_pgdat
kswapd
  classzone_idx가 사용되는 곳

include/linux/gfp.h 의 gfp속성 참고
get_page_from_freelist에서 
if ((alloc_flags & ALLOC_CPUSET) &&
    !cpuset_zone_allowed_softwall(zone, gfp_mask))
        continue;

cpuset (7)
  HARDWALL, SOFTWALL???



__get_free_pages  /* common */
	alloc_pages
		alloc_pages_node
			__alloc_pages
				__alloc_pages_nodemask		<- ‘heart’ of the zoned buddy allocator
					get_page_from_freelist 	<- 이 함수 완료
					__alloc_pages_slowpath







2013.11.23

__zone_watermark_ok

ALLOC_WMARK_MIN  <- 0
ALLOC_WMARK_LOW  <- 1
ALLOC_WMARK_HIGH <- 2

alloc_flags에서 2개의 비트만 검사한다.
mark = zone->watermark[alloc_flags & ALLOC_WMARK_MASK];

=======================================================
from Professional Linux Kernel (p.174)
=======================================================
pages_min, pages_high, and pages_low are "watermarks" used when pages are swapped out. The kernel can write pages to hard disk if insufficient RAM memory is available. These three elements influence the behavior of the swapping daemon.  <--- kswapd

ㅁ If more than pages_high pages are free, the state of the zone is ideal.

    free pages > pages_high - 메모리가 충분하다.

ㅁ If the number of free pages falls below pages_low, the kernel begins to swap pages out onto the hard disk.

    free pages < pages_low - 하드 디스크로 swap out을 시작한다.

ㅁ If the number of free pages falls below pages_min, the pressure to reclaim pages is increased because free pages are urgently needed in the zone. Chapter 18 will discuss various means of the kernel to find relief.

    free pages < pages_min - 페이지 회수를 강하게 실시한다.

=======================================================





#define wake_up_interruptible(x)    __wake_up(x, TASK_INTERRUPTIBLE, 1, NULL)


kswapd
  kswapd_try_to_sleep 에서 DEFINE_WAIT(wait)

#define DEFINE_WAIT(name) DEFINE_WAIT_FUNC(name, autoremove_wake_function)
autoremove_wake_function
  default_wake_function
    try_to_wake_up

깨우는 곳
wakeup_kswapd
  wake_up_interruptible(&pgdat->kswapd_wait);




mm/page_alloc.c
#define ALLOC_NO_WATERMARKS #define ALLOC_WMARK_MIN #define ALLOC_WMARK_LOW #define ALLOC_WMARK_HIGH #define ALLOC_HARDER #define ALLOC_HIGH
#define ALLOC_CPUSET
0x01 /* don’t check watermarks at all */ 0x02 /* use pages_min watermark */
0x04 /* use pages_low watermark */
0x08 /* use pages_high watermark */
0x10 /* try to alloc harder */
0x20 /* __GFP_HIGH set */
0x40 /* check for correct cpuset */


10011 (supervisor)


Q. arm이 interrupt mode에서 다시 interrupt를 받을 수 있는가?


* softirq
#define softirq_count() (preempt_count() & SOFTIRQ_MASK)


arch/arm/kernel/entry-armv.S
#ifdef CONFIG_MULTI_IRQ_HANDLER
globl  handle_arch_irq   <- 공간을 만들어 주는 부분

arch/arm/kernel/setup.c:setup_arch
handle_arch_irq = mdesc->handle_irq;

arch/arm/kernel/smp.c:handle_IPI
  __inc_irq_stat

#define __inc_irq_stat(cpu, member) __IRQ_STAT(cpu, member)++

#define __IRQ_STAT(cpu, member) (irq_stat[cpu].member)

검사하는 부분
#define local_softirq_pending() \
    __IRQ_STAT(smp_processor_id(), __softirq_pending)



__local_bh_disable((unsigned long)__builtin_return_address(0), SOFTIRQ_OFFSET);
	add_preempt_count(cnt);




autoremove_wake_function 에서는
  default_wake_function
    try_to_wake_up에서 curr->private에 current를 전달 받아 깨워주는데, 원래 깨워줄 task를 전달하는 게 아닌가?

__wake_up_common 에서 list_for_each_entry_safe
  <- __wake_up_common을 조금 더 보자.

congested BDI … <- (밀집한, 혼잡한) backing device info
http://lwn.net/Articles/326552/

page dirty flush 역할을 이렇게 변해 왔다.
bdflush -> pdflush -> per-BDI flusher

pdflush는 dirty pages를 디스크로 쓰는 kernel thread인데,
    sync() 함수를 통해 명시적으로 수행되거나,
    page cache가 페이지를 다 소비하거나, 메모리에 너무 오래 있거나 /proc/sys/vm/dirty_ration를 넘었을 경우 묵시적으로 수행된다.





-----------------------------------------------------------------------------------

Misleading OOM messages
  [from] http://barriosstory.blogspot.kr/2009/05/misleading-oom-messages.html

  "Failure to reclaim memory"
  "Unable to satisfy memory allocation request and not making
progress reclaiming from other sources."

시스템의 free page가 zone->watermark이하인 상태에서 회수가 더 이상 진행되지 못한 경우에 발생.

  http://linux-mm.org/OOM
-----------------------------------------------------------------------------------





2013.11.30

io_schedule_timeout
  ; 왜 io wait을 고정적인 timeout 값동안 기다리는지?
    이 기간동안은 TASK_UNINTERRUPTIBLE로 진행한다.

PREEMPT_ACTIVE <- 증가되는 곳은 __cond_resched, preempt_schedule_irq



struct thread_info, which holds all required processor-specific low-level information about the thread.
struct task_struct

<sched.h>
struct thread_info {
    …
}

<include/linux/sched.h>
union thread_union {
    struct thread_info thread_info;
    unsigned long stack[THREAD_SIZE/sizeof(long)];
};






2013.12.07

PF_MEMALLOC <- 현재 메모리를 allocation 중이다.

from ‘Professional linux kernel architecture’

It is invoked after the PF_MEMALLOC flag has been set for the task to indicate to the remaining kernel code that all subsequent memory allocations are needed in the search for memory.



__perform_reclaim 에서

	current->flags |= PF_MEMALLOC;		// task의 flags에 설정한다. Process Flag. 선언위치도 include/linux/sched.h.

	try_to_free_pages();

	current->flags &= ~PF_MEMALLOC;


__alloc_pages_slowpath 에서

	if (current->flags & PF_MEMALLOC)	// 이미 reclaim이 실행 중이라면 재귀 호출을 막기 위해 nopage로 이동한다.
		goto nopage;


It may be necessary for try_to_free_pages to allocate new memory for its own work. As this additional memory is
needed to obtain fresh memory


__alloc_pages_slowpath 에서 PF_MEMALLOC 이 켜져 있을 경우 goto nopage.
주석을 보면 direct reclaim의 재귀를 막는다는 의미이다.
  Avoid recursion of direct reclaim

zone_reclaim 에서 PF_MEMALLOC 이 켜져 있을 경우 goto nopage.
scan을 진행하지 않고 ZONE_RECLAIM_NOSCAN을 반환.






/sys/fs/cgroup/cpuset

Frequency meterk
ernel/cpuset.c








classzone_idx  <- 결국 zone idx인데 classzone_idx는 무슨 의미인가? highest
- wakeup_kswapd
- kswapd 자체에도 classzone_idx가 있다.
    balanced_classzone_idx

https://lkml.org/lkml/2010/12/10/180
high-order 할당을 위해 kswapd가 깨어났을 경우, kswapd는 caller에 의해 사용 가능한 가장 높은 zone을 알 수 있다.
할당 중에 이 index는 lowmem_reserve[]를 선택하는데 사용된다. (__zone_watermark_ok에 구현된 내용)
이 lowmem_reserve는 zone_watermark_ok에서 watermark를 계산하는데 사용될 것이다.

When kswapd is woken up for a high-order allocation, it takes account of
the highest usable zone by the caller (the classzone idx). During
allocation, this index is used to select the lowmem_reserve[] that
should be applied to the watermark calculation in zone_watermark_ok().


node를 balancing할 때, kswapd는 가장 높은 unbalanced zone을 classzone index로 생각한다.
이 값은 최소 caller의 classzone_idx이거나 그보다 큰 값이 될 것이다.
그러나 sleeping_prematurely() 함수는 가장 낮은 zone을 classzone index로 삼을 것이다.

When balancing a node, kswapd considers the highest unbalanced zone to be the
classzone index. This will always be at least be the callers classzone_idx
and can be higher. However, sleeping_prematurely() always considers the
lowest zone (e.g. ZONE_DMA) to be the classzone index. This means that
sleeping_prematurely() can consider a zone to be balanced that is unusable
by the allocation request that originally woke kswapd. This patch changes
sleeping_prematurely() to use a classzone_idx matching the value it used
in balance_pgdat().



__alloc_pages_nodemask에서 preferred_zone을 채운다.
get_page_from_freelist에서 classzone_idx = zone_idx(preferred_zone);




/*
 * This struct contains information about a zone in a zonelist. It is stored
 * here to avoid dereferences into large structures and lookups of tables
 */
struct zoneref {
    struct zone *zone;  /* Pointer to actual zone */
    int zone_idx;       /* zone_idx(zoneref->zone) */
};

/*
 * One allocation request operates on a zonelist. A zonelist
 * is a list of zones, the first one is the 'goal' of the
 * allocation, the other zones are fallback zones, in decreasing
 * priority.
…
 */
struct zonelist {
    struct zonelist_cache *zlcache_ptr;          // NULL or &zlcache
    /** 20130629
     * zoneref 구조체의 배열을 선언
     *
     * 20130907
     * MAX_ZONES_PER_ZONELIST : 총 NODE 수 * zone 종류 개수
     **/
    struct zoneref _zonerefs[MAX_ZONES_PER_ZONELIST + 1];

/* pgdat의 node마다 zonelists를 생성… */
build_all_zonelists()
  __build_all_zonelists
    set_zonelist_order() <-- UMA이기 때문에 ZONELIST_ORDER_ZONE.
    build_zonelists()
      j = build_zonelists_node(pgdat, zonelist, 0, MAX_NR_ZONES - 1);
          (pgdat를 참조해 설정된 zone들을 zonelist의 zone_refs에 추가한다.)
        zoneref_set_zone(zone, zonelist->_zonerefs[nr_zones++])



build_zonelists()
  local_node = pgdat->node_id;

  j = build_zonelists_node(pgdat, zonelist, 0, MAX_NR_ZONES - 1);
  local_node + 1 ~ MAX_NUMNODES까지
    build_zonelists_node
  0              ~ local_node까지
    build_zonelists_node


pgdat->classzone_idx

node_zones        <- 자기 자신의 zone목록
node_zonelists    <- 전체 node의 zonelist







watermark는 zone마다 존재.
pfmemalloc_watermark_ok <- pfmemalloc도 watermark 체크를 한다.

#define min_wmark_pages(z) (z->watermark[WMARK_MIN])
#define low_wmark_pages(z) (z->watermark[WMARK_LOW])
#define high_wmark_pages(z) (z->watermark[WMARK_HIGH])


* vm_event_item는? 언제 확인 가능하고 어떤 백데이터로 사용될 수 있냐?




20131214


#define zone_idx(zone)      ((zone) - (zone)->zone_pgdat->node_zones)

zone_pgdat ; free_area_init_core에서 zone이 속한 node의 pgdat에 대한 포인터


add_wait_queue
    __add_wait_queue
prepare_to_wait
    __add_wait_queue





shrinker? 

http://lwn.net/Articles/414149/
https://www.google.co.kr/#newwindow=1&q=drivers+staging
http://lwn.net/Articles/324279/

http://kernelnewbies.org/
http://linux-mm.org/
http://lwn.net/
http://www.tldp.org/LDP/tlk/tlk-toc.html




20131221

spin_lock_irq      - local irq를 disable 하되, save는 할 필요 없다. 인터럽트 루틴에서 사용되지 않는 경우?
spin_lock_irqsave  - 이전 상태를 save한다.

local_irq_disable





2014.01.04
__perform_reclaim
  try_to_free_pages
    do_try_to_free_pages
      shrink_zones        <- 전체 zone 중에서 gfp_mask 아래의 zone들에 대해서 수행
        shrink_zone
          lruvec = mem_cgroup_zone_lruvec
          shrink_lruvec(lruvec, sc)
              shrink_list
              …


struct page
  _count      <- refcount
  _mapcount   <- count of ptes mapped in mms,
                 to show when page is mapped & limit reverse map searches

__pagevec_lru_add     <- pvec이 나타내는 page들을 zone의 타입별 lru list로 이동시킨다.
  pagevec_lru_move_fn <- page->count는 만들어 지는 순간 1, get_page 하면 +1.
    이 함수는 항상 release_pages를 호출한다.
      release_pages는 usage count를 감소시키고, 그 결과 0이 되었다면 page를 lru에서 제거. 즉, 참조되지 않는데 lru에만 남아 있을 경우
      그러면 lru_move 해줄 떄마다 release 되는데?

_mapcount의 reset 값은 -1, pagetables에 매핑될 때마다 증가시켜주는 부분은?

page_add_file_rmap     <- _mapcount
page_add_new_anon_rmap

  * reverse mapping : Professional Linux Kernel Architecture 4.8 참고



MEMCG를 사용하지 않는다면 lruvec은 zone 마다 하나씩 존재한다.
struct zone {
    // free_area_init_core에서 초기화
    struct lruvec lruvec;
};

struct lruvec {
    // lru list에 대한 vector이다.
    struct list_head lists[NR_LRU_LISTS];
    struct zone_reclaim_stat reclaim_stat;    // recent_rotated, recent_scanned
#ifdef CONFIG_MEMCG                           // reclaim 과정에서 몇 개 active->inactive,
    struct zone *zone;                        //               몇 개 읽었냐
#endif
};

### 과거 lruvec에 해당하는 내용이 struct zone 에 직접 포함되어 있었던 듯 하다.
    Professional Ch.3의 Memory Zones를 보면 나와 있다.



========================================================================================

2014.01.11

lru list의 끝에서부터 (cache에 올라올 가능성이 가장 낮은 것부터) 하나씩 가져온다.
  head에 도달했다면 더 이상 prefetch 하지 않는다.

shrink_active_page | shrink_inactive_page
    isolate_lru_pages
        prefetchw_prev_lru_page		// lru의 끝에서부터 data cache에 올린다.
        __isolate_lru_page		// lru의 끝에서부터 page들을 떼어낸다 (이 동작이 scan이다)
    // 떼어낸 페이지들을 판단해 page_referenced 페이지들은 rotated로 count.
    //   그 중 실행파일의 file cache page는 l_active에 저장
    // 남은 페이지들은 l_inactive에 저장
    move_active_pages_to_lru(l_active)	// l_active, l_inactive의 페이지들을 lruvec의 active, inactive lru list에 추가(앞쪽).
    move_active_pages_to_lru(l_inactive)//  함수 내에서 page의 _count를 감소시켜 0이 되면, l_hold에 넣는다.
    free_hot_cold_page_list		// l_hold에 등록된 page들을 cold page로 free.


page가 active, inactive 상태인 것은 무엇을 의미하나?

scan_control은 try_to_free_pages에 들어 있음.
  -> 이 속성을 참고해 isolate_mode가 결정된다.
  -> isolate_mode는 __isolation_lru_page의 지시 속성이다.

page->mapping
  struct address_space  <- 이게 뭐지?
struct address_space swapper_space 

page의 refcount를 의미하는 _count 멤버를 증가시키는 것이 get_page..

isolate_lru_pages를 하고 나서
  isolate 전까지 scan한 페이지 수는 zone->pages_scanned에 저장  /* reclaim 이후 scan한 페이지의 수 누적 */
  isolate 한 페이지의 수는 reclaim_stat->recent_scanned;    /* 다른 항목은 recent_rotated */

* cond_resched에 대해 공부하자
* struct vm_area_struct

mlocked_vma_newpage
  -> vma에 lock이 걸려 있으면 page의 flag에 반영한다.



	putback_lru_page
		if page가 evictable하다면
			lru_cache_add_lru (active lru에 넣어준다)

	page flags의 enum type.
		PG_active flag에 대한 function : PageActive, SetPageActive, ClearPageActive
		PG_referenced



rmap : referenced map  <- 다음주 분석하기로 함!!!



========================================================================================

2014.01.18

o 현재 config 결과로
  UML이나 doxygen으로 만들어 따라갈 수 있는 방법은?
  ddd에서 보여주듯이 전체적인 구조를 놓고 한 눈에 파악하고 싶은데 그림 없나?



mem_map : struct page *의 시작 위치를 나타내는 전역변수

  o alloc_node_mem_map 에서 할당
  o #define page_to_pfn __page_to_pfn
    #define __pfn_to_page(pfn)  (mem_map + ((pfn) - ARCH_PFN_OFFSET))
    특정 pfn이 물리 메모리의 시작 pfn에서 얼마만큼 떨어져 있는지 offset을 구해
    mem_map으로부터 해당 pfn의 struct page의 위치를 구한다.


###  Understanding the Linux Kernel : 3. Processes

structure page 주요 속성

- flags
    Array of flags (see Table 8-2). Also encodes the zone number to which the page frame belongs.
- _count
    Page frame's reference counter.
- _mapcount
    Number of Page Table entries that refer to the page frame (-1 if none)
- private
    Available to the kernel component that is using the page.
    If the page is free, this field is used by the buddy system.
- mapping
    "Reverse Mapping for Anonymous Pages" in Chapter 17
- index
    Used by several kernel components with different meanings. For instance, it identifies the position of the data stored in the page frame within the page's disk image or within an anonymous region (Chapter 15), or it stores a swapped-out page identifier ( Chapter 17).
- lru
    Contains pointers to the least recently used doubly linked list of pages.






###  Professional Linux Kernel Architecture : 18.6 Page Reclaim

Figure 18-11 “Big picture”

Direct page reclaim : 메모리 부족으로 할당이 실패하였을 경우 호출
Swap Daemons        : kswapd는 NUMA node마다 하나씩 실행된다.

qemu로 vexpress를 emulation 했을 경우 zone이 1개 있고, kswapd도 하나 돌아간다.

# cat /proc/zoneinfo 
Node 0, zone   Normal
…
# ps -ef | grep kswapd
  302 0          0:00 [kswapd0]


공통으로 호출하는 함수는 shrink_zone이다.
  shrink_active_list
  shrink_inactive_list - shrink_page_list



========================================================================================

2014.01.25

slab/slub/slob

  - slub은 무엇인가?
    slab allocator에서 변형된 메모리 할당자이다.
    리눅스의 주요 메모리 관리자는 buddy와 slab이 있다.
    buddy는 page size 이상의 페이지들을 관리할 때 사용되며, slab은 그 이하 크기의 메모리를 관리할 때 사용된다.
    

  - 언제 사용되나?
  - 주요 api는?
  - 할당과 해제는 어떻게 이루어지나?
  - performance에 대한 측정과 tuning point는?

    cat /proc/slabinfo
    cat /sys/kernel/slab/

우선 현재 분석 중인 커널 소스를 보면 slub이라는 이름을 가진 파일이 두 개 존재한다.
  mm/slub.c
       * SLUB: A slab allocator that limits cache line use instead of queuing
       * objects in per cpu and per node lists.
       *
       * The allocator synchronizes using per slab locks or atomic operatios
       * and only uses a centralized lock to manage a pool of partial slabs.

  include/linux/slub_def.h
       * SLUB : A Slab allocator without object queues.







free_area_init_node
	free_area_init_core
		mmemap_init == memmap_init_zone
			init_page_count(page);     // _count    : 1
			reset_page_mapcount(page); // _mapcount : -1


__free_pages_bootmem
  모든 페이지 _count는 0, 첫번째 page의 _count만 1로 만들어 __free_pages 호출
  __free_pages(page, order);

__free_pages
    if (put_page_testzero(page)) {
      if (order == 0)
        free_hot_cold_page(page, 0);     // percpu에 추가
      else
        __free_pages_ok(page, order);    // buddy에 추가
    }

__free_pages_ok
    free_one_page
        __free_one_page


get_page 
    atomic_inc(&page->_count);
put_page
    if (unlikely(PageCompound(page)))
    else if (put_page_testzero(page))
      __put_single_page(page);

__put_single_page
    __page_cache_release(page);
    free_hot_cold_page(page, 0);




struct zone
  flags
     상위 비트들에는 zone 정보 기록
     set_page_section
     set_page_zone
     set_page_node

page_zone
  page로 zone 자료구조 찾아올 때 사용


wmark_min : reserved pages
wmark_low : 
wmark_high : 


alloc_pages
  페이지 디스크립터 구조체 주소를 반환
__get_free_pages
  선형주소를 반환, 따라서 선형주소와 계속 매핑되지 않는 high memory 영역에서는 할당 받을 수 없다.


Action Modifier
Zone Modifier
Type Flags


====================================================
HIGHMEM mapping
====================================================

가상 메모리 중 highmemory 영역을 page와 mapping 시키는 함수.

kmap        				// sleepable. interrupt routine에서 사용 불가.
					// PKMAP_BASE  PAGE_OFFSET-1 사이에 매핑됨
	kmap_high
		map_new_virtual 	// 매핑할 위치를 찾으면 pkmap_count 1
					// set_pte_at
		pkmap_count++

	kmap_high_get			// page가 매핑 되었다면 매핑된 VA를 리턴. pkmap_count++

kmap_atomic				// non-sleepable. interrupt routine에서 사용 가능
					// fff00000    fffdffff 사이에 매핑됨
					// set_top_pte

pkmap_counter
  0 아무도 매핑하고 있지 않다
  1 매핑한 뒤 해제한 상태, tlb flush는 하지 않아 당분간 사용할 수 없다.
  2> 

page_address_htable
  페이지프레임과 영구적인 페이지 매핑 사이 추적


P.339 메모리 영역 관리 할 차례


========================================================================================

2014.02.08

cache에 대한 자료구조
kmem_cache_t

struct kmem_cache {
	struct kmem_cache_cpu __percpu *cpu_slab;
	…
	struct kmem_cache_node *node[MAX_NUMNODES];
};


  모기향책 p.390
  리눅스 커널의 이해 p.342
kmem_cache_init
	kmem_cache_open (“kmem_cache_node”)
	kmem_cache_open (“kmem_cache”)

	kmem_cache_alloc
	create_kmalloc_cache("kmalloc-96”)
	create_kmalloc_cache("kmalloc-192”)
	create_kmalloc_cache("kmalloc”)		// 2의 배수


/* kmem_cache slab이 초기화 된 이후에 호출 */
kmem_cache_create
	__kmem_cache_create
kmem_cache_destroy


kmem_cache_open은 최초 kmem_cache 매커니즘을 시작하기 위한 동작.
	kmem_cache_init과 create_kmalloc_cache에서 호출됨.
	kmem_cache_init은 초기화 과정에서 kmem_cache_node와 kmem_cache를 생성.
	

kmem_cache_create
	runtime시에 새로운 kmem_cache를 생성


create_kmalloc_cache
	kmem_cache_alloc
	kmem_cache_open




oo_make    <- 상위 16비트에 order를 저장, 하위 16비트에 objects의 수를 저장

slab_destroy
kmem_freepages
    free_pages

인터페이스
kmem_cache_alloc
	slab_alloc
kmem_cache_free
	slab_free

virt_to_head_page 사용 이유 : 특정 object가 포함된 struct page *가 리턴되는데, 이게 슬랩을 의미한다.

kmem_getpages
	alloc_pages


struct kmem_cache {
	struct kmem_cache_cpu __percpu *cpu_slab;
	…
	int cpu_partial;    /* Number of per cpu partial objects to keep around */
};

struct kmem_cache_cpu {
	void **freelist;    /* Pointer to next available object */
	unsigned long tid;  /* Globally unique transaction id */
	struct page *page;  /* The slab from which we are allocating */
	struct page *partial;   /* Partially allocated frozen slabs */
};

struct kmem_cache_node {
};


kmem_cache_alloc
__kmalloc
    slab_alloc			// slab_alloc은 __kmalloc_node, __kmalloc 등에서도 호출됨
	c->freelist		// fast-path인 경우 kmem_cache_cpu의 freelist가 가리키는 object를 리턴
	__slab_alloc		// freelist에 object가 NULL인 경우, 또는 node 정보가 불일치인 경우
		local_irq_save.
		new_slab_objects
			get_partial		// 이것이 실패했을 경우 new_slab을 호출
			new_slab

		early_kmem_cache_node_alloc	// slub allocator가 초기화 되기 전에는 직접 호출
			new_slab		// struct page * 리턴. 
				allocate_slab	// slab을 할당한다.
					alloc_slab_page	// page allocator로부터 page를 할당
				inc_slabs_node



enum slab_state {	// slab allocator의 상태
	DOWN,
	…
};


kmemcheck
https://www.kernel.org/doc/Documentation/kmemcheck.txt

CONFIG_SLUB_STATS


// page가 가리키는 memory의 virtual address 주소
start = page_address(page);
last = start;

for_each_object(p, s, start, page->objects) {
	setup_object(s, page, last);
	set_freepointer(s, last, p);
	last = p;
}



new_slab의 동작
	- 각 object의 freepointer를 설정한다.

	- page->freelist = start;	// 첫번째 free object의 위치로 설정
	- page->inuse = page->objects;	// inuse는 사용 중인 object의 개수
	- page->frozen = 1;		// 최초에 frozen


slab object의 offset : offset 값은 metadata의 크기만큼이고, 이후에 freepointer가 위치한다.

kmem_cache_node는 무엇을 관리하기 위한 것인가?
	- 다음과 같은 인터페이스 함수들이 있다.
		get_node

kmem_cache 구조체의 마지막 항목이 다음과 같다.
	struct kmem_cache_node *node[MAX_NUMNODES];
node의 개수만큼 kmem_cache_node의 pointer를 갖고 있다.



early_kmem_cache_node_alloc

kmem_cache
	kmem_cache_cpu
	자체 자료구조
	kmem_cache_node


runtime시에 호출하는 함수는
kmalloc_node
	__kmalloc_node


get_node	; kmem_cache를 받아 해당 node에 대한 kmem_cache_node를 리턴





========================================================================================

20140301

이전 분석코드의 값을 ddd로 확인

pcpu_build_alloc_info
	alloc_size : 32KB
	ai->unit_size = alloc_size / upa;


pcpu_embed_first_chunk 호출시
	PAGE_SIZE를 atom_size로 삼는다.

pcpu_size_to_slot
	size : 16
	pcpu_unit_size : 32768

slot이라는 개념은? 왜 size를…
	slot:2
	pcpu_nr_slots:15




struct pcpu_chunk {
	struct list_head    list;       /* linked to pcpu_slot lists */
	…
};

pcpu_setup_first_chunk 에서 전역 변수들에 대한 설정을 한다.

static int pcpu_unit_pages __read_mostly;
static int pcpu_unit_size __read_mostly;
static int pcpu_nr_units __read_mostly;
static int pcpu_atom_size __read_mostly;
static int pcpu_nr_slots __read_mostly;
static size_t pcpu_chunk_struct_size __read_mostly;


PCPU_SLOT_BASE_SHIFT
	unit 32개가 하나의 slot

pcpu_slot ; list head에 대한 배열. pcpu_setup_first_chunk 에서 slot의 개수만큼 list_head를 할당

	pcpu_size_to_slot 는 chunk의 free_size로 slot index를 반환한다.
	할당/해제가 이루어질 때마다 pcpu_chunk_relocate가 호출되어 필요한 경우 chunk가 연결되는 slot을 갱신한다.

     [*|*][*|*][*|*][*|*][*|*] . . . [*|*]
chunk  |
    {[*|*]}
       |
    {[*|*]}
       |
    {[*|*]}
       ..




========================================================================================

20140308

현재 분석 위치
kmem_cache_init
	kmem_cache_open
		…
		init_kmem_cache_nodes
		alloc_kmem_cache_cpus
			__alloc_percpu		// <— percpu의 세계로 빠짐


__alloc_percpu
	pcpu_alloc
		mutex_lock(&pcpu_alloc_mutex)
		spin_lock_irqsave(&pcpu_lock, flags)



pcpu_populate_chunk
	pcpu_alloc_pages	; page 할당
	pcpu_map_pages		; page와 vmalloc address range mapping
		__pcpu_map_pages
			map_kernel_range_noflush
				vmap_page_range_noflush


	— vmalloc은 percpu 분석 후 분석하기로 함 -
vmap_page_range_noflush
	vmap_pud_range
		vmap_pmd_range


__addr_to_pcpu_ptr(chunk->base_addr + off)

pcpu_first_chunk ; 0x810ba100
chunk->base_addr ; 0x8109b000

pcpu_base_addr : first chunk에서 pcpu가 할당받은 가장 작은 값 (8109b000)

80844000 __per_cpu_load
80844000 __per_cpu_start     (.data..percpu)
80844000 cpu_loops_per_jiffy




chunk
	nr_unit


pcpu_alloc_area
	percpu 할당



========================================================================================

20140315

_this_cpu_generic_cmpxchg_double
	transaction id와 비교할 다른 변수 2개에 대해 cmpxchg.
	if (pcpu1 == oval1 && pcpu2 == oval2)
		pcpu1 = nval1, pcpu2 = nval2;

	preemption enable 상태, interrupt disable 상태 (spinlock을 사용하지는 않았음)

kmem_cache_open은 handmade function.
	kmem_cache 구조체의 본체 설정, init_kmem_cache_nodes 초기화, alloc_kmem_cache_cpus 초기화.
	free_kmem_cache_nodes는 node 개수만큼 kmem_cache_free를 하고 변수를 NULL로 초기화 했다.

  +———————————————+
  |       *       | ——— struct kmem_cache_cpu
  +———————————————+
  |               |
  |               |
  |               |
  |               |
  |               |
  |               |
  |               |
  |               |
  +———————————————+
  | * | * | * | * |  ——— 각각은 struct kmem_cache_node
  +———————————————+

	init_kmem_cache_nodes에서는 slab_state가 DOWN인 경우
		early_kmem_cache_node_alloc으로 node를 받아온다.

	

	virt_to_head_page
		: object가 속해 있는 slab을 리턴한다.
		: slab instance를 struct page*로 표현한다.
	new_slab
	slab_alloc
	slab_free




kmem_cache_init

	struct kmem_cache 자체도 slub allocator를 통해 할당 받는다.
	하지만 아직 slub allocator를 사용할 수 없으므로, kmem_cache_open을 통해 초기화 한다.

	/* kmem_cache_open for slab_state == DOWN. */
	kmem_cache = (void *)__get_free_pages(GFP_NOWAIT, order);	// buddy로부터 메모리 할당

	kmem_cache_node = (void *)kmem_cache + kmalloc_size;

	kmem_cache_open(kmem_cache_node, "kmem_cache_node",		// kmem_cache_open으로 kmem_cache_node를 관리하는 struct kmem_cache 초기화
	    sizeof(struct kmem_cache_node),
	    0, SLAB_HWCACHE_ALIGN | SLAB_PANIC, NULL);

	slab_state = PARTIAL;

	temp_kmem_cache = kmem_cache;
	kmem_cache_open(kmem_cache, "kmem_cache", kmem_size,
	    0, SLAB_HWCACHE_ALIGN | SLAB_PANIC, NULL);
	kmem_cache = kmem_cache_alloc(kmem_cache, GFP_NOWAIT);		// slab instance 생성
	memcpy(kmem_cache, temp_kmem_cache, kmem_size);

	temp_kmem_cache_node = kmem_cache_node;
	kmem_cache_node = kmem_cache_alloc(kmem_cache, GFP_NOWAIT);
	memcpy(kmem_cache_node, temp_kmem_cache_node, kmem_size);




	kmem_cache_create	; 새로운 kmem_cache struc 생성
	kmem_cache_alloc	; slub으로부터 kmem_cache object 하나 생성

		“kmem_cache_node”
		“kmem_cache”

	kmem_cache_free
	


========================================================================================

20140322

kmem_cache_create
	__kmem_cache_create
		s = kmalloc
		kmem_cache_open (s)
		sysfs_slab_add		// <— /sys/kernel/slab





pcpu_create_chunk
	pcpu_alloc_chunk





========================================================================================

20140329


linux/mm/vmalloc.c
	- Support of BIGMEM added by Gerhard Wichert
	- SMP-safe vmalloc/vfree/ioremap
	- Major rework to support vmap/vunmap
	- Numa awareness

/*** Page table manipulation functions ***/


vmalloc/vmap/ioremap
	o Documentation/arm/memory.txt
		VMALLOC_START	VMALLOC_END-1

	o Professional Linux Kernel Architecture
		3.5.7 Allocation of Discontiguous Pages in the Kernel

	o Understanding the Linux Kernel
		8.3. Noncontiguous Memory Area Management


vmalloc 관련 - barrios 정리문서
https://app.box.com/shared/bss1x8cq5x




========================================================================================

20140405

* memblock의 물리메모리를 mapping 하는 부분

setup_arch
	paging_init
		map_lowmem
			create_mapping


	vm_map_ram
		vb_alloc or alloc_vmap_area
		vmap_page_range
			if fail, vm_unmap_ram

	vm_unmap_ram
		vb_free
			vunmap_page_range






========================================================================================

20140412

new_vmap_block

vmap_block : vmap_area를 block 단위로 관리
vmap_block_queue : per_cpu_var.





========================================================================================

20140419

purge_fragmented_blocks
vmap/vunmap 정리







mm_init
	…
	vmalloc_init();		// vmlist에 등록되어 있던 entry를 vmap_area로 생성해 등록



struct vmap_area


__vmalloc
	__vmalloc_node
		__vmalloc_area_node

vmap
__vmalloc_area_node
	map_vm_area (vmap, vmalloc 공통)
		vmap_page_range
			vmap_page_range_noflush (공통)

pcpu_alloc
	pcpu_populate_chunk
		pcpu_alloc_pages
		pcpu_map_pages
			__pcpu_map_pages
				map_kernel_range_noflush
					vmap_page_range_noflush (공통)

vmalloc
	__vmalloc_node_flags
		__vmalloc_node
			__vmalloc_node_range
				__get_vm_area_node


__get_vm_area_node
	vmlist를 순회하며 적합한 entry를 찾는다.




free_unmap_vmap_area_noflush
	unmap_vmap_area
		vunmap_page_range
	free_vmap_area_noflush
		if (vmap_lazy_nr > lazy_max_pages())
			try_purge_vmap_area_lazy


try_purge_vmap_area_lazy
	__purge_vmap_area_lazy
		purge_fragmented_blocks_allcpus
			purge_fragmented_blocks


free_vmap_block



new_vmap_block









vmap_block
	free, dirty
	alloc_map
	dirty_map






========================================================================================

20140426

	HZ	- 1초에 발생하는 tick 수
	jiffies -

	sched_class : callback function (handler) interface
		kernel/sched/sched.h 에 정의
	
	kernel/sched 아래 scheduler에 따라 각각 함수가 존재한다.
		CONFIG에 따라 특정 스케쥴러가 포함되지 않는다.
		obj-y += core.o clock.o idle_task.o fair.o rt.o stop_task.o

	runqueue의 root domain
		sched_class의 관계는?


	root domain




	NO_HZ : 스케줄링 클럭 tick을 줄이기 위한 방법
	https://www.kernel.org/doc/Documentation/timers/NO_HZ.txt

	CONFIG_NO_HZ=y		; 일반적인 경우. idle CPU에서 scheduling tick의 발생을 막는다.
	CONFIG_NO_HZ=n		; vexpress의 경우. scheduler tick의 발생을 막지 않는다.
	CONFIG_NO_HZ_FULL	; rt의 경우 사용가능. CPU에서 idle 상태이거나 하나의 task만 실행 가능한 경우 tick의 발생을 막는다.


	start_kernel의 초기…
	tick_init();		; clockevent notifier를 등록한다.
	boot_cpu_init();	; 부팅시 사용된 cpu를 cpu masks에 등록한다.



	SCHED_SOFTIRQ
		bottom halfs의 종류 : softirq, tasklet, workqueue


	CONFIG_HOTPLUG인 경우 cpuinit/cpuinitdata 등 영역에 저장됨.

		register_cpu_notifier로 등록된 notifier block을 호출하는 곳은?


	fair.c




========================================================================================

20140510

	struct mm_struct
		struct vm_area_struct *mmap;
	struct vmap_area
		va_start, va_end ; address 구간 정보와 rb_node, list에 등록할 수 있는 포인트를 갖고 있다.
	struct vm_struct
		vmalloc, ioremap, pcpu_create_chunk 등을 통해 mapping되는 주소에 대한 구조체.
		struct page **pages와 vaddr을 멤버로 갖고 있다.

	struct vm_area_struct



	Documentation/filesystems/sysfs.txt
	fs/sysfs/symlink.c
	/sys/kernel/slab 아래 예를 들어 kmem_cache 항목을 살펴보면 됨



	/* Walk a vmap address to the struct page it maps. */
	struct page *vmalloc_to_page(const void *vmalloc_addr)
		; 궁금한 점은 pcpu_addr_to_page에서 이 함수를 호출한다.

	pcpu_map_pages
	pcpu_set_page_chunk(pages[pcpu_page_idx(cpu, i)], chunk)

	첫번째 chunk인 경우 고정된 주소 공간에 만들어 지지만, 다른 chunk들은 동적으로 생성된다.
	mapping 되는 page의 index에 해당하는 chunk 구조체의 주소를 적어준다.

	__pcpu_ptr_to_addr(ptr) <- 이해가 필요하다.


	slub의 slowpath (alloc, free 모두)를 공부하자.
	pcpu_create_chunk 분석.
		1. chunk 구조체를 할당 받고 초기화
		2. chunk가 사용할 data 공간을 할당 받음 (vm_struct)
		3. chunk의 주소


	pcpu ptr을 해제할 때는 map 정보만 update 되고,
	실제 메모리 회수인 pcpu_recliam은 workqueue에 등록되어 호출된다.

	free_partial 분석 필요

	slow-path
		kmem_cache_alloc 등 -> slab_alloc -> __slab_alloc
		kmem_cache_free 등 -> slab_free -> __slab_free

	free_slab -> __free_slab


	RCU
	rcutree.c:call_rcu_sched (= call_rcu)


	주소 변환
static __always_inline void *lowmem_page_address(const struct page *page)
	return __va(PFN_PHYS(page_to_pfn(page)));









========================================================================================

20140517
	struct idr
		struct idr_layer

	clockevents and dynticks
	http://lwn.net/Articles/223185/
		CONFIG_NO_HZ_FULL


	page frame에 대한 관리
		- bootmem allocator
		- buddy allocator
		- slab allocator (policy : slub)
		- 

	kmem_cache_alloc
	kmalloc/kzalloc



========================================================================================

20140524

	try_to_free_pages
		/* direct reclaim에 해당하는 부분 */
		do_try_to_free_pages
			shrink_zones
				shrink_zone
					shrink_lruvec
						shrink_list
							shrink_active_list
	
							; 최대 nr_to_scan만큼 isolate 했다가 적당한 lru로 다시 putback.
							shrink_inactvie_list
								shrink_page_list


	wait queue 이용
	prepare_to_wait()
	io_schedule_timeout() or something
	finish_wait()

	wait_on_page_bit 분석해야 함
	page_referenced 추후분석


	lru list - active/inactive (eviction 가능한 page들을 등록한 list)
	
	shrink_active_list

	shrink_inactive_list


	KSM: Kernel Samepage Merging


	page_lock_anon_vma가 복잡한 이유…?
	anon_vma_free에서 anon_vma_lock, anon_vma_unlock을 호출하는 이유는?





========================================================================================

20140531

	* rmap : reverse mapping (Professional Linux Kernel Architecture 4.8)
		mm/rmap.c - physical to virtual reverse mappings

	page table : virtual -> physical

	특정 page를 참고하는 모든 프로세스의 페이지 테이블 엔트리 정보에 대한 자료구조.
	swap-out될 때 해당 페이지를 참고하는 페이지 테이블에 기록되어야 한다.

	1. When a page is ‘mapped’,
	   it is associated with a process but ‘need not necessarily be in active use’.

	2. The number of ‘references to a page’ indicates how actively the page is used.
	   In order to determine this number, the kernel must first establish a link
	   between a page and all its users and must then resort to a few tricks to find
	   out how actively the page is used.


	struct page {
		…
		atomic_t _mapcount;
		…
	};

	_mapcount는 page를 공유하는 point가 얼마나 되는지를 나타낸다.
	최초값 -1을 가지며, reverse mapping 자료구조에 추가되면서 0이 되고, 추가로 mapping될 때마다 1씩 증가한다.


	try_to_unmap ; page가 mapping된 모든 process의 pagetable에서 page를 unmap 한다.
		try_to_unmap_anon
			try_to_unmap_one
		try_to_unmap_file
			try_to_unmap_one
		


	__do_page_fault
		handle_mm_fault
			handle_pte_fault
				pte_mkyoung


	* page flags
		pageflags로 살펴본… http://studyfoss.egloos.com/5512112
		Professional Linux kernel	chap.3 하단 페이지 번호로 152.



========================================================================================

20140607

	The Page Frame Reclaimation Algorithm (PFRA)

	RSS : anon + file 으로 사용 중인 page 수

	Q. 여러 process에 의해 공유되는 메모리도 swap의 대상이 되는 것인가?

	Q. anon_vma? 생성해서 넣어주는 부분은?

		The anon_vma element serves as a pointer to the management structure that is associated with
		each list and comprises a list head and an associated lock.

	anon_vma_chain에 등록하는 과정을 살펴봐야 한다. (현재까지 루틴에서는 나오지 않았음)
		anon_vma_init은 추후 등장.

	dup_mm
		dup_mmap
			anon_vma_fork
				anon_vma = anon_vma_alloc();
				avc = anon_vma_chain_alloc(GFP_KERNEL);
				anon_vma->root = pvma->anon_vma->root;
				get_anon_vma(anon_vma->root);
				anon_vma_chain_link(vma, avc, anon_vma);

	anon_vma_chain_link
		list_add(&avc->same_vma, &vma->anon_vma_chain);
		list_add_tail(&avc->same_anon_vma, &anon_vma->head);




	Understanding the Linux Kernel
		ch17.2.1 Reverse Mapping for Anonymous Pages
	Professional Linux Kernel Architecture
		ch16. Page and Buffer Cache
	
	swap 관련 내용 (ULK 17.4.6  The Swap Cache)
		mm/swap_state.c
		struct address_space swapper_space;



	try_to_unmap_file의 경우
		prio_tree_iter를 순회한다.
		Priority Search Tree (PST)

	try_to_free_swap

	try_to_rlease_page
		if   mapping->a_ops->releasepage
		else try_to_free_buffers
			drop_buffers

	Q. is_page_cache_freeable의 의미는?
	Q. page flag 중 swapbacked?

	UTLK ch15. Page Caches 봐야함 (address_space 포함)
		radix tree
	writeback 봐야함.

	filemap이란?
	pagemap? https://www.kernel.org/doc/Documentation/vm/pagemap.txt



	try_to_unuse
		swap_writepage



========================================================================================

2014.06.14
	handle_pte_fault
		!pte_present
			pte_none
				do_anonymous_page
			pte_file ; L_PTE_FILE
				do_nonlinear_fault


	PageAnon
		page->mapping & PAGE_MAPPING_ANON	; user VMA에 mapping 되었을 때



/**
 * page_is_file_cache - should the page be on a file LRU or anon LRU?
 * @page: the page to test
 *
 * Returns 1 if @page is page cache page backed by a regular filesystem,
 * or 0 if @page is anonymous, tmpfs or otherwise ram or swap backed.
 * Used by functions that manipulate the LRU lists, to sort a page
 * onto the right LRU list.
 *
 * We would like to get this info without a page flag, but the state
 * needs to survive until the page is last deleted from the LRU, which
 * could be as far down as __page_cache_release.
 */
/** 20140104
 * page가 file LRU / anon LRU에 속하는 것인지 리턴.
 * page가 regular filesystem에 근거한 page cache page라면 1, 그렇지 않다면 0을 리턴
 **/
static inline int page_is_file_cache(struct page *page)
{
    return !PageSwapBacked(page);
}





========================================================================================

2014.06.21

	IPI message

	송신부


	smp_call_function_single
		- 목적지 cpu가 현재 cpu라면 인터럽트를 막은 상태에서 바로 실행

		- 그렇지 않다면 generic_exec_single를 통해 IPI_CALL_FUNC_SINGLE을 날린다.

	enum ipi_msg_type {
	    IPI_TIMER = 2,
	    IPI_RESCHEDULE,
	    IPI_CALL_FUNC,
	    IPI_CALL_FUNC_SINGLE,
	    IPI_CPU_STOP,
	};


	수신부
	handle_IPI

		case IPI_CALL_FUNC:
			irq_enter();
			generic_smp_call_function_interrupt();
			irq_exit();

		case IPI_CALL_FUNC_SINGLE:
			irq_enter();
			generic_smp_call_function_single_interrupt();
			irq_exit();




	/* kernel/rcu.h 분석해야 함 */
	struct rcu_dynticks

	set_task_cpu

	rcutree.c
		rcu_irq_enter
		rcu_irq_leave




	/* vexpress의 경우 ct_ca9x4_init_cpu_map 에서 gic_raise_softirq 등록 */
	smp_cross_call(&mask, IPI_CPU_STOP);


========================================================================================

2014.06.28


	_mod_timer, lock_timer_base, del_timer_sync depth가 깊어 추후 분석.
	kernel/timer.c
		del_timer_sync

	처음 ALLOW_WMARK_LOW 주고, get_page_from_freelist를 시도.
		get_page_from_freelist에서는 메모리를 할당할 zone을 가져올 때 dirty page가 limit에 도달한 zone에서는 시도하지 않는다.

	__alloc_pages_slowpath

	#define ALLOC_WMARK_MIN  : 
	#define ALLOC_WMARK_LOW  :
	#define ALLOC_WMARK_HIGH : 

	free pages 값이 water mark 아래로 떨어지면 alloc fail.
	ALLOC_HARDER : water mark 값이 더 커진다.
	ALLOC_HIGH   : water mark 값이 크다.


========================================================================================

20140705

	get_mems_allowed, put_mem_allowed에서 read/write seqlock을 사용한다.

	seqlock - linux/seqlock.h
	read critical section  : 
	write critical section : 


	kmalloc
	__get_pages_from_freelist


	* __builtin_constant_p 는 인수가 컴파일 시 상수로 알려져 있으면 정수 1을 반환하고 그렇지 않으면 0을 반환합니다.


========================================================================================

20140712

	lib/idr.c

		objects에 integer ID를 할당하고, id로 object를 찾을 때 사용.
		kernel address space에 존재하는 timer 객체에 대해 user address space에서 접근할 때,
		id를 제공하여 객체에 접근할 수 있다.

		- idr_get_new(struct idr *idp, void *ptr, int *id)
			; assign a new ID for the pointer ptr and return it via id

		- void *idr_find(struct idr *idp, int id)
			; return the pointer corresponding to id

		- void idr_remove(struct idr *idp, int id)
			; clear the entry for id


		- sub_alloc / sub_remove


struct idr_layer {
    unsigned long        bitmap; /* A zero bit means "space here" */
    struct idr_layer __rcu  *ary[1<<IDR_BITS];
    int          count;  /* When zero, we can release it */
    int          layer;  /* distance from leaf */
    struct rcu_head      rcu_head;
};

struct idr {
    struct idr_layer __rcu *top;		// IDR layer의 최상단. tree의 root.
    struct idr_layer *id_free;			// 
    int       layers; /* only valid without concurrent changes */
    int       id_free_cnt;
    spinlock_t    lock;
};



	o kernel/events/core.c

		perf_event_init

			idr_init (&pmu_idr)			; pmu_idr을 초기화.

			perf_pmu_register (pmu, name, type)	; pmus에 pmu를 등록.
				idr_pre_get (&pmu_idr)		; idr_layer 구조체를 id_free에 리스트로 채워 넣는다.
				idr_get_new_above (&pmu_idr)

			pmu하나에 pmu_idr이 하나씩 생성되고, 각 event type마다 integer 값이 생성된다.


		perf_event_open					; SYSCALL로 제공. fd가 리턴되고, ioctl (perf_ioctl) 명령을 받을 수 있는 index로 사용된다.

			perf_event_alloc

				perf_init_event
					pmu = idr_find(&pmu_idr, event->attr.type)	; user에서 attr로 넘어온 pmu_idr로 mapping 했던 pmu를 받아온다.
					pmu->event_init(event);


	o arch/arm/kernel/perf_event.c


		perf_cpu_context (per cpu)
			perf_event_context (ctx, *task_ctx 하나씩 존재)



	o sys에 device 등록

		device_initialize
		dev_set_name
		dev_set_drvdata
		device_add

		put_device

	o perf package 설치 후 명령 실행
		perf list
		sudo perf top



	sub_alloc 분석 중.
		pa는 0 ~ MAX_LEVEL-1. 0은 leaf.

		pa [leaf]…[top][NULL]는 다음 순서로 채워짐.

		starting_id가 65라 가정. idp->layers는 2가 된다.
		id => 65
		p => top
		l => layers - 1 = 1

		n = (id >> (IDR_BITS*l)) & IDR_MASK;	// 2 (0~31, 32~63)
		bm = ~p->bitmap;			// | | | | | … | | | n을 제외한 모두 1이라 가정.
		m = find_next_bit(&bm, IDR_SIZE, n);	// n:2, m:3

		if (m != n) {
			sh = IDR_BITS*l;		// sh:5
			id = ((id >> sh) ^ n ^ m) << sh; // (2 ^ 2 ^ 3) << 5 = 3 * 32 = 96
		}

	sub_remove 분석 중.
		최대 bit shift 값과 삭제할 id로 호출된다.
		p  [*] ———> idp->top
		paa [*]———> [**]     // pa의 layer당 path 상의 각 node를 가리킴.
		pa [NULL][&idp->top][삭제할 id가 속한 하위 layer 위치][**][**][**][**]

		예) 삭제할 id: 65, shift: 5
		


20140719

	perf_pmu_register

	register_cpu_notifier

	blocking_notifier_chain_register

	struct swevent_htable
		struct swevent_hlist

	kernel/event.core.c
		


2014.08.16

	note quiescent state
	note_new_gpnum

	다른 grace period

	rcu_assign_pointer
	

		rcu_start_gp_per_cpu
	
	rcu_preempt_boost_start_gp



	softirq handler, rcu_kthread
		rcu_process_callbacks	/* Do RCU core processing for the current CPU. */
			for_each_rcu_flavor(rsp)
				__rcu_process_callbacks
					rcu_process_gp_end
						__rcu_process_gp_end
					rcu_check_quiescent_state
					if (cpu_has_callbacks_ready_to_invoke(rdp))
						invoke_rcu_callbacks(rsp, rdp);

	invoke_rcu_core
		raise_softirq(RCU_SOFTIRQ);



	CONFIG_RCU_BOOST일 경우에만 early_initcall(rcu_spawn_kthreads)로 호출.
	rcu_spawn_kthreads
		kthread_run(rcu_kthread, “rcu_kthread”);



	
	synchronize_rcu() : wait until a grace period has elapsed.
		PREEMPTIVE : 
		non-PREEMPTIVE : 
	call_rcu() : callback form of synchronize_rcu()


	rcu_start_gp 호출 시점
		1. rcu_report_qs_rsp

		2. force_quiescent_state

		3. rcu_prepare_for_idle

		4. call_rcu_sched, call_rcu_bh
		   call_rcu, kfree_call_rcu

			__call_rcu
				__call_rcu_core 여기


	rcu_process_gp_end : 현재 gp가 끝났을 때 이 cpu에 대한 callback을 진행해 gp가 끝났음을 표시한다.
	rcu_process_gp_end 호출 시점
		rcu_process_callbacks <- 호출은 rcu_kthread
		open_softirq에 대한 callback. RCU_SOFTIRQ에 의한 callback.


	
	모든 cpu가 qs state에 들어갔다면 end_gp

	1. idle에 들어갈 때
	2. 이미 idle 상태일 때

	context switch이 발생하면 synchronize_rcu가 끝났다고 하는 것인지?


	open_softirq(RCU_SOFTIRQ, rcu_process_callbacks);
	raise_softirq(RCU_SOFTIRQ)가 불리는 시점
		- invoke_rcu_core 호출 시점
			rcu_do_batch
			rcu_check_callbacks
			__call_rcu_core
			rcu_prepare_for_idle


	completed gpnum
		gpnum은 gp가 시작되면 ++로 증가되어 부여된다.

	gp 시작

	barrios 문서에서는 아래와 같이 설명하는데, PREEMPTION RCU일 경우 
		“이렇게 시스템의 모든 CPU에서 context switch를 하는 것은 이전에 모든 RCU read-side critical sections들이 모두 일을 끝마쳤다는 것을 의미하게 되는 것이다.”
	

	synchronize_rcu
		synchronize_sched
			if (rcu_blocking_is_gp())
				return;
			wait_rcu_gp(call_rcu_sched);

	rdp 구조체
		struct rcu_head *nxtlist;
		struct rcu_head **nxttail[RCU_NEXT_SIZE];

		rcu_head은 single list로 쭉 연결되어 있고,
			[next [*], func [*]]
		nxttail은 batch 단위로 갱신시켜주기 위해 rcu_head의 next를 가리키는 포인터들이다.

	rcu_head를 지니는 구조체 (struct rcu_head를 포함하는 객체들)
		nxplist ~ nxttail[RCU_DONE_TAIL]   ; done

	rcu_do_batch /* callback 함수 처리 */
		rdp->qlen_lazy -= count_lazy; /* # of lazy queued callbacks */


2014.08.23

	__schedule
		/*
		 * Note a context switch.  This is a quiescent state for RCU-sched,
		 * and requires special handling for preemptible RCU.
		 * The caller must have disabled preemption.
		 */
		rcu_note_context_switch
			rcu_sched_qs			// sched 동작에 의한 qs를 기록한다.
			rcu_preempt_note_context_switch	// 이해???


	rcu_check_callbacks
		rcu_sched_qs
		rcu_bh_qs

	__rcu_pending
		check_cpu_stall
		…




	kfree_cru
		__kfree_rcu
			kfree_call_rcu
				if CONFIG_PREEMPT_RCU
					__call_rcu(…, rcu_preempt_state, 1)
				else
					__call_rcu(…, rcu_sched_state, 1)

	call_rcu
		if CONFIG_PREEMPT_RCU
			__call_rcu(…, &rcu_preempt_state, 0)
		else
			call_rcu = call_rcu_sched
			__call_rcu(…, &rcu_sched_state, 0)


	

2014.08.30

	__schedule


	handle_IPI
		case IPI_TIMER:
			irq_enter();
			ipi_timer();
				evt->event_handler(evt);
			irq_exit();
			break;		


	tick_setup_periodic(newdev, 0);
		tick_set_periodic_handler(dev, broadcast); // broadcast = 0
			if (!broadcast)
				dev->event_handler = tick_handle_periodic;


	sp804_timer_interrupt			// trace에서 실제 호출된 부분
		evt->event_handler(evt);



	call_rcu (= call_rcu_sched)

	모든 cpu에서 qs가 발생한 뒤에, rcu_report_qs_rsp까지 탄다.
	이후 대기 중인 callback을 호출하는 부분은?
		rcu_do_batch

	rcu_process_callbacks	// 호출하는 곳 1. RCU_SOFTIRQ handler 2. rcu_kthread
				// 1. RCU_SOFTIRQ를 raise 하는 곳 : invoke_rcu_core
				// 



	/* check하는 부분 */
	// jiffies가 timer interrupt에 의해 update 되는 부분
	tick_handle_periodic	/* tick_setup_periodic, */
		tick_periodic
			if (tick_do_timer_cpu == cpu) {
				do_timer(1)
					jiffies_64 += ticks;	// ticks = 1.
			}

			update_process_times
				…
				rcu_check_callbacks(cpu, user_tick);		// Check to see if this CPU is in a non-context-switch quiescent state
					if (rcu_pending(cpu))
						invoke_rcu_core();



	* softirq handler, rcu_kthread
		rcu_process_callbacks	/* Do RCU core processing for the current CPU. */
			for_each_rcu_flavor(rsp)
				__rcu_process_callbacks
					rcu_process_gp_end
						__rcu_process_gp_end
					rcu_check_quiescent_state

	rcu_check_quiescent_state -> rcu_report_qs_rdp -> rcu_report_qs_rnp -> rcu_report_qs_rsp


	rcu_check_quiescent_state
		…
		if (!rdp->passed_quiesce)
			return;

		rcu_report_qs_rdp(rdp->cpu, rsp, rdp, rdp->passed_quiesce_gpnum);



	rcu_report_qs_rsp
		rsp->completed = rsp->gpnum;
		rsp->fqs_state = RCU_GP_IDLE;





	* read-side critical section
		“rcu_read_lock과 rcu_read_unlock의 사이에서는 절대 block하거나 sleep해서는 안된다는 semantics가 있다고 이전에 언급하였다.
		 그러므로 CPU가 context switch를 수행하게 되면 이전에 그 CPU에서 수행되었던 모든 RCU read-side critical section period는
		 완전히 끝났다는 것을 보장할 수 있 게 된다. 이러한 규칙을 모든 CPU에 대해 적용하면, 즉 모든 CPU가 한번씩 context switching을 하는 것을…” - barrios문서

		rcu_read_lock	// CONFIG_PREEMPT_RCU가 아닐 경우 preempt_disable로 처리.
		{ critical section }
		rcu_read_unlock

		schedule() 함수는 preempt disabled 상태에서 호출되지 않는다. (선점이 발생하는 시점은 irq, syscall 종료시점이다)
			- user, idle 상태인 경우 QS라고 할 수 있는 근거.
		역으로 context_switch가 발생했다면 rcu read-side critical section이 아니라는 것이고, QS라고 note 한다.
		따라서 schedule() 함수가 호출되면 rcu_note_context_switch()를 호출하고, rcu_sched_qs()에서 passed_quiesce로 처리한다.

		timer interrupt

=====================================================================
[PREEMPT] 실제 선점은 언제 발생하는가?
=====================================================================
	A. irq 복귀시점
	B. syscall 등 이후 ret_to_user


1.
__irq_svc:		// CPSR 0x200001d3
    svc_entry
    irq_handler

#ifdef CONFIG_PREEMPT
    /** 20140816
     * tsk에 thread_info를 받아와 선점 카운트와 flags를 추출한다.
     * 선점 카운트가 0이 아니라면, 즉 선점불가라면 flags를 0으로 초기화 시킨다.
     * flags에 TIF_NEED_RESCHED가 켜있다면 svc_preempt 루틴을 실행하고 돌아온다.
     **/
    get_thread_info tsk
    ldr r8, [tsk, #TI_PREEMPT]      @ get preempt count
    ldr r0, [tsk, #TI_FLAGS]        @ get flags
    teq r8, #0              @ if preempt count != 0
    movne   r0, #0              @ force flags to 0
    tst r0, #_TIF_NEED_RESCHED
    blne    svc_preempt
#endif
	…
    svc_exit r5

2.
#ifdef CONFIG_PREEMPT
    /** 20140816
     * bl이 호출되어 lr이 변경되기 전에 백업을 받아둔다.
     * preempt_schedule_irq를 호출해 선점한 뒤, 다시 flags를 가져와
     * _TIF_NEED_RESCHED가 켜있다면 다시 선점함수를 호출하고,
     * 그렇지 않다면 복귀한다.
     **/
svc_preempt:
    mov r8, lr
1:  bl  preempt_schedule_irq        @ irq en/disable is done inside
    ldr r0, [tsk, #TI_FLAGS]        @ get new tasks TI_FLAGS
    tst r0, #_TIF_NEED_RESCHED
    moveq   pc, r8              @ go again
    b   1b
#endif


3.
/** 20140824
 * 인터럽트 컨텍스트의 커널 선점금지로부터 schedule()을 호출하는 진입점.
 * 인터럽트 금지 상태에서 호출되어 인터럽트 금지 상태로 복귀하므로,
 * 인터럽트로부터 재귀적 호출을 막는다.
 **/
asmlinkage void __sched preempt_schedule_irq(void)
{
    struct thread_info *ti = current_thread_info();

    /* Catch callers which need to be fixed */
    BUG_ON(ti->preempt_count || !irqs_disabled());

    do {
        /** 20140824
         * 선점 중 상태로 만들고, interrupt 가능 상태에서
         * schedule 함수를 호출해 선점시킨다.
         **/
        add_preempt_count(PREEMPT_ACTIVE);
        local_irq_enable();
        __schedule();				// <— __schedule() 함수실행
        local_irq_disable();
        sub_preempt_count(PREEMPT_ACTIVE);


4.
static void __sched __schedule(void)
{
    struct task_struct *prev, *next;
    unsigned long *switch_count;
    struct rq *rq;
    int cpu;

need_resched:
    preempt_disable();
    cpu = smp_processor_id();
    rq = cpu_rq(cpu);
    rcu_note_context_switch(cpu);		// <— rcu_note_context_switch 호출
    prev = rq->curr;


5.
/** 20140824
 * context switch 발생을 기록한다.
 **/
void rcu_note_context_switch(int cpu)
{
    trace_rcu_utilization("Start context switch");
    rcu_sched_qs(cpu);
    rcu_preempt_note_context_switch(cpu);
    trace_rcu_utilization("End context switch");
}
EXPORT_SYMBOL_GPL(rcu_note_context_switch);


6.
/** 20140823
 * scheduler 동작에 의한 qs를 기록한다.
 *
 * gp 시작 이후로 qs가 한 번이라도 발생했는지 정보만 알면 되므로,
 * 호출될 때마다 현재 gpnum과 passed_quiesce 상태값을 업데이트 한다.
 **/
void rcu_sched_qs(int cpu)
{
    struct rcu_data *rdp = &per_cpu(rcu_sched_data, cpu);

    rdp->passed_quiesce_gpnum = rdp->gpnum;
    barrier();
    if (rdp->passed_quiesce == 0)
        trace_rcu_grace_period("rcu_sched", rdp->gpnum, "cpuqs");
    rdp->passed_quiesce = 1;
}



2014.09.06

rcu_check_callbacks 분석



	GICv2 Spec. v2.0
		* Distributor
		* CPU interface

		ID0  -     15 : SGI (Software-generated interrupt)

		ID16 -     31 : PPI (Private Peripheral Interrupt)
			This is a peripheral interrupt that the Distributor can route to any of a specified combination of processors.
		ID32 - ID1019 : SPI (Shared Peripheral Interrupt)
			This is a peripheral interrupt that is specific to a single processor.


	kernel/irq/irqdomain.c : irq_domain이 무엇인가?
	kernel/irq/chip.c

	[from] https://www.kernel.org/doc/Documentation/IRQ-domain.txt

	irq_domain interrupt number mapping library

	Linux kernel의 디자인은 하나의 큰 번호 공간을 사용해 IRQ source마다 다른 번호를 나눠서 쓰고 있다.
	interrupt controller가 하나일 때는 단순하지만, 여러 개의 interrupt controller가 사용될 때,
	커널은 Linux IRQ 번호가 겹치지 않도록 번호를 제공해야 한다.

	많은 interrupt controller가 유일한 irqchips로 등록되고, 증가하는 추세를 보여준다 :
	예를 들면 GPIO 컨트롤러처럼 다른 종류의 서브드라이버들은 독립적인 CB 매커니즘을 재구현하지 않고,
	irqchips로 모델링 하여 IRQ 코어시스템을 사용한다.

	…


	irq_desc : irq에 대한 descriptor
	irq_chip : hardware interrupt chip descriptor
	irq_data : irq마다 irq_chip, irq_domain 관련된 정보를 보유한다.



2014.09.13
	architecture

	kernel
	* request api
		request_irq
			=> request_threaded_irq
		request_any_context_irq
		request_percpu_irq		


	wfi
	wfe <-> sev
		ex) spin_lock

	IPI
		handle_IPI : handler
		smp_cross_call : caller, GIC는 gic_raise_softirq


	/* tick notifier 등록 */
	tick_init
		clockevents_register_notifier(&tick_notifier);

	/* tick notify */
	clockevents_config_and_register
		clockevents_register_device
			clockevents_do_notify
				raw_notifier_call_chain()
	// 호출하는 곳 : v2m_timer_init, percpu_timer_setup(smp_prepare_cpus 또는 secondary_start_kernel에서 호출)

	clockevents_register_device
		clockevents_do_notify(CLOCK_EVT_NOTIFY_ADD, dev);


	/* notify handler 동작 */
	tick_notify
		case CLOCK_EVT_NOTIFY_ADD:
			tick_check_new_device	/* percpu_timer_setup -> twd_timer_setup core마다 한 번씩 호출 */
				tick_setup_device
					if (td->mode == TICKDEV_MODE_PERIODIC)
						tick_setup_periodic(newdev, 0);







	ddd로 확인한 결과 twd에서 tick_periodic

	__setup_irq(irqaction을 등록하는 함수)를 호출하는 곳
		setup_irq, setup_percpu_irq, request_threaded_irq, request_percpu_irq
		setup류는 Used to statically setup interrupts in the early boot process.


=====================================================================









	/* kernel/softirq.c */

	/*
	 * preempt_count and SOFTIRQ_OFFSET usage:
	 * - preempt_count is changed by SOFTIRQ_OFFSET on entering or leaving
	 *   softirq processing.
	 * - preempt_count is changed by SOFTIRQ_DISABLE_OFFSET (= 2 * SOFTIRQ_OFFSET)
	 *   on local_bh_disable or local_bh_enable.
	 * This lets us distinguish between whether we are currently processing
	 * softirq and whether we just have bh disabled.
	 */



	/* include/linux/hardirq.h */

	thread_info의 preempt_count를 쪼개 사용한다.
	#define preempt_count() (current_thread_info()->preempt_count)
	

	#define hardirq_count() (preempt_count() & HARDIRQ_MASK
	#define softirq_count() (preempt_count() & SOFTIRQ_MASK)
	#define irq_count() (preempt_count() & (HARDIRQ_MASK | SOFTIRQ_MASK | NMI_MASK))

	#define in_interrupt()      (irq_count())		// HARDIRQ, SOFTIRQ 포함.

	IPI 핸들러에서
	irq_enter
	irq_exit

	preempt_count의 하위 8비트만 선점 count를 기록할 때 사용된다.
	위쪽은 softirq, hardirq, nmi 등의 용도로 사용된다.
	특히 0x40000000은 PREEMPT_ACTIVE로 현재 thread가 선점되었음을 표시한다.

	__schedule() 분석필요.
	svc_preempt ; entry-armv.S
		preempt_schedule_irq

	set_tsk_need_resched
	preempt_check_resched



	#define softirq_count() (preempt_count() & SOFTIRQ_MASK)
	#define in_serving_softirq()    (softirq_count() & SOFTIRQ_OFFSET)




2014.09.20

=====================================================================
  vexpress 실행화면
	twd가 29번, timer가 34번으로 등록되어 있다.
	twd는 각 core의 local timer이다. timer는 0번 core에서 35번만 발생하고, 이후 증가하지 않고 있다.
	Timer broadcast interrupts는 한 번도 발생하지 않았다.


 # cat /proc/interrupts
           CPU0       CPU1       CPU2       CPU3       
 29:        967        960        942        940       GIC  twd			// ct_ca9x4_init_irq에서 등록한 timer watchdog
 34:         35          0          0          0       GIC  timer		// v2m_timer_init … sp804_clockevents_init
 36:          0          0          0          0       GIC  rtc-pl031
 37:         55          0          0          0       GIC  uart-pl011
 41:          0          0          0          0       GIC  mmci-pl18x (cmd)
 42:          0          0          0          0       GIC  mmci-pl18x (pio)
 44:          9          0          0          0       GIC  kmi-pl050
 45:        101          0          0          0       GIC  kmi-pl050
 47:          0          0          0          0       GIC  eth0
IPI0:          0          0          0          0  Timer broadcast interrupts
IPI1:        634        457        133        291  Rescheduling interrupts
IPI2:          1          2          1          2  Function call interrupts
IPI3:          0          0          0          0  Single function call interrupts
IPI4:          0          0          0          0  CPU stop interrupts
Err:          0
/ # 


	gic_notifier


	IPI_RESCHEDULE 사용 예
		load_balance()
			resched_cpu(env.dst_cpu);
				resched_task(cpu_curr(cpu));
					smp_send_reschedule(cpu);
						smp_cross_call(cpumask_of(cpu), IPI_RESCHEDULE);

	
	IPI_CALL_FUNC_SINGLE 사용예
		flush_tlb_page()
			smp_call_function_many
				smp_call_function_single
					generic_exec_single	// 다른 cpu인 경우
						IPI_CALL_FUNC_SINGLE

	clockevent_config_and_register
	


	start_kernel
	—————————
	prio_tree_init() : prio tree를 초기화 한다.
		http://studyfoss.egloos.com/5194196
		http://studyfoss.egloos.com/5194452
		http://studyfoss.egloos.com/5199543
	
	init_timers() : notify를 주어 tvec_base를 초기화.

	softirq_init()
	timekeeping_init() : timekeeper 관련 변수 초기화.
	time_init() : system_timer 설정. v2m_timer.init = v2m_timer_init
		static struct sys_timer v2m_timer = {
		    .init   = v2m_timer_init,
		};



2014.09.27
	* softirq

	The softirq and tasklet are both kind of bottom-halves mechanism. Sleep is not allowed because they run under interrupt context not process context.
		
	Whenever a system call is about to return to userspace, or a hardware interrupt handler exits, any ‘software interrupts’ which are marked pending
	 (usually by hardware interrupts) are run (kernel/softirq.c).


	softirq와 tasklet 관련 소스는 sortirq.c에 같이 존재.
	/sys/devices/system/cpu/cpu0 online에 0을 지정하면 drivers/base/cpu.c의 store_online 함수가 실행된다.
	‘0’이 들어오면 cpu_down
			__cpu_die

		cpu_idle
			cpu_die
				platform_cpu_die
					platform_do_lowpower
						wfi();
					“b   secondary_start_kernel" // wfi에서 깨어난 뒤


	‘1’이 들어오면 cpu_up


	vector_irq
		// svc로 전환
		// exception 발생 당시의 mode에 따라 호출할 routine을 찾음.
		//   svc일 경우 __irq_svc

	__irq_svc:
		svc_entry
		irq_handler	// gic_handle_irq -> handle_IRQ -> irq_enter, generic_handle_irq, irq_exit
		svc_exit	// svc에서 복귀하여 exception code로 진입하는 매크로


	__do_softirq
		irq enable 상태에서 softirq action을 실행한다.


Kernel code can tell if it is running in interrupt context by calling the function in_interrupt( ), which takes no parameters and returns nonzero if the processor is currently running in interrupt context, either hardware interrupt or software interrupt.

A function related to in_interrupt( ) is in_atomic( ). Its return value is nonzero whenever scheduling is not allowed; this includes hardware and software interrupt contexts as well as any time when a spinlock is held. In the latter case, current may be valid, but access to user space is forbidden, since it can cause scheduling to happen. Whenever you are using in_interrupt( ), you should really consider whether in_atomic( ) is what you actually mean. Both functions are declared in <asm/hardirq.h>


	interrupt_context
	process_context

	kernel은 hardirq, softirq 모두 in_interrupt()가 참으로, interrupt context라 간주한다.





2014.10.04
	idle loop에서 RCU는 read-side critical section을 무시한다.

	nest 횟수만큼 벗어나야 idle로 진입

	rcu_idle_enter
		
	rcu_idle_exit



	NO_HZ & SMP
		RCU_FAST_NO_HZ



2014.10.11

	* top-half / bottom-half
		: bottom half 실행시에는 모든 인터럽트가 enable된 상태이다.
		  보통 top-half에서 device-specific 버퍼에 디바이스 데이터를 저장하고, bottom-hal에서 실행될 수 있도록 스케쥴 한 뒤 종료한다.
	
	  top-half에 등록 - request_irq()

	  tasklet 초기화 - tasklet_init()
	  tasklet 예약 - tasklet_schedule()


	* softirq와 tasklet
		: kernel 2.3부터 추가되어 BH를 대체한 bottom-halfs.
	softirq - compile 시에 정적으로 정의되며, 같은 타입의 softirq가 동시에 여러 프로세서에서 실행될 수 있다. 네트워킹과 같이 속도에 민감한 작업은 softirq로 실행한다.
	tasket - softirq를 기반으로 동적으로 정의되며, 같은 타입의 tasklet은 동시에 여러 프로세서에서 실행될 수 없다. 따라서 속도를 희생하는대신, 사용 편의성을 제공한다. 대체로 tasklet이면 충분하다.

	__do_softirq에서 함수를 실행 할 때, local_irq_enable() 후 실행한다.

	

	rcu_check_callbacks   : update_rocess_times에서 호출 <- tick handler
	rcu_process_callbacks : rcu_kthread에서 호출


	run_timer_softirq
		hrtimer_run_pending
		if (jiffies < timer_jiffies)
			__run_timers()


	* kernel/time/Kconfig
		: hrtimer, NO_HZ(dynticks)는 oneshot 방식으로 동작한다.
		  vexpress는 정의되어 있지 않지만, exynos의 경우 아래 두 config가 포함되어 있다.

	HIGH_RES_TIMERS
		select TICK_ONESHOT

	NO_HZ
		select TICK_ONESHOT





2014.10.18
	grace period : removal phase가 완료되기 전 접근한 read-side critical section이 끝난 시점.

	rcu_start_gp
		하나의 gp를 마친 뒤 호출될 수도 있고, removal phase 이후 시작될 수 있다.
		다음 gp를 detect하기 위한 준비과정으로 hierarchy를 재초기화 한다.

	synchronize_rcu
		1) PREEMPT_RCU인 경우
		wait_rcu_gp
		2) PREEMPT_RCU가 아닌 경우
		synchronized_sched


	cpu_notify
	clockevents_notify
	

	
	void wake_up_new_task(struct task_struct *p)
		set_task_cpu(p, select_task_rq(p, SD_BALANCE_FORK, 0));

	.select_task_rq     = select_task_rq_fair,



2014.10.25
	북마크 중국어 페이지부터…

	Professional Linux Kernel Architecture
		15.2.4 Dynamic Timers

	The kernel needs data structures to manage all timers registered in the system.
	검사는 timer interrupt마다 매번 수행해야 한다.


	tick_nohz_stop_sched_tick
		get_next_timer_interrupt : analyzes the timer wheel and discovers
					   the jiffy value at which the next event is due. 



2014.11.01

	tick_do_update_jiffies64

	do_timer(ticks) {
		jiffies_64 += ticks;
		…
		http://www.hanbit.co.kr/network/view.html?bi_id=1443
	}


	struct timekeeper - clocksource


	high-res timer & dynticks
	http://studyfoss.egloos.com/viewer/5268468
		clocksource : 시간 정보를 읽어오기 위한 객체(장치)이다.
		clock_event_device : 특정 시간에 이벤트(인터럽트)를 발생시키는 장치이다.
	- clock event는 주기적 동작여부에 따라
		CLOCK_EVT_FEAT_PERIODIC
		CLOCK_EVT_FEAT_ONESHOT   ; hrtimer, dynticks에서 사용하는 방식.


	Professional Linux Kernel Architecture. Ch.15
		CLOCK_MONOTONIC : system이 부팅된 이후 0부터 시작
		CLOCK_REALTIME  : system의 실제 시간

	https://www.kernel.org/doc/Documentation/timers/highres.txt
	High resolution timers and dynamic ticks design notes

	* kernel/irq/manage.c의 request_percpu_irq 분석해야 함.
		arch/arm/mach-vexpress/ct-ca9x4.c twd_init 부분 함께 볼 것.


	http://stackoverflow.com/questions/3523442/difference-between-clock-realtime-and-clock-monotonic
	==================================================================================================================
	CLOCK_REALTIME represents the machine's best-guess as to the current wall-clock, time-of-day time.
	As Ignacio and MarkR say, this means that CLOCK_REALTIME can jump forwards and backwards as the system
	time-of-day clock is changed, including by NTP.

	CLOCK_MONOTONIC represents the absolute elapsed wall-clock time since some arbitrary, fixed point in the past.
	It isn't affected by changes in the system time-of-day clock.

	If you want to compute the elapsed time between two events observed on the one machine without an intervening reboot,
	CLOCK_MONOTONIC is the best option.
	==================================================================================================================


	hrtimer.c는 항상 포함.
		CONFIG_NO_HZ, CONFIG_HIGH_RES_TIMERS일 경우 CONFIG_TICK_ONESHOT



2014.11.08

	현재 분석 흐름
	tick_nohz_idle_enter
		__tick_nohz_idle_enter
			tick_nohz_stop_sched_tick
				…
				get_next_timer_interrupt


	for_each_domain의 주석에 나와 있는 RCU’s qs transition의 의미는?
	http://sunjinyang.wordpress.com/2010/10/06/linux-kernel-scheduling-domains-and-classes/


	Greedy hrtimer expiration
	http://lwn.net/Articles/461592/

	_softexpires (soft) : timer의 가장 빠른 만료시간.
	node.expires(hard) : _softexpires + slack(또는 delta로 지정된 값)



2014.11.15

	kernel/time/Kconfig
		TICK_ONESHOT

		NO_HZ
			select TICK_ONESHOT
		HIGH_RES_TIMERS
			select TICK_ONESHOT




	tick_check_new_device
		tick_setup_device
			tick_next_period = ktime_get();	// 초기화 되는 부분




	* init_timers
		timer_cpu_notify(&timers_nb, (unsigned long)CPU_UP_PREPARE, (void *)(long)smp_processor_id());
		register_cpu_notifier(&timers_nb);
		open_softirq(TIMER_SOFTIRQ, run_timer_softirq);

	* hrtimers_init
		hrtimer_cpu_notify(&hrtimers_nb, (unsigned long)CPU_UP_PREPARE, (void *)(long)smp_processor_id());
		register_cpu_notifier(&hrtimers_nb);
		open_softirq(HRTIMER_SOFTIRQ, run_hrtimer_softirq);



	run_timer_softirq
		hrtimer_run_pending();
		if (time_after_eq(jiffies, base->timer_jiffies))
			__run_timers(base);

	hrtimer_run_pending
		if (tick_check_oneshot_change(!hrtimer_is_hres_enabled()))
			hrtimer_switch_to_hres();

	hrtimer_switch_to_hres
		if (tick_init_highres()) {…}
			tick_switch_to_oneshot(hrtimer_interrupt)

		tick_setup_sched_timer	// tick emulation timer를 설정한다.
			struct tick_sched *ts = &__get_cpu_var(tick_cpu_sched);
			hrtimer_init(&ts->sched_timer, CLOCK_MONOTONIC, HRTIMER_MODE_ABS);
			ts->sched_timer.function = tick_sched_timer;				// hrtimer CB function 지정
			hrtimer_set_expires(&ts->sched_timer, tick_init_jiffy_update());	// expires 설정

			hrtimer_start_expires
				hrtimer_start_range_ns
					__hrtimer_start_range_ns
						switch_hrtimer_base : if necessary
						hrtimer_set_expires_range_ns
						timer_stats_hrtimer_set_start_info
						enqueue_hrtimer
						hrtimer_enqueue_reprogram

	tick_sched_timer	/* CONFIG_HIGH_RES_TIMERS */	
		if (tick_do_timer_cpu == cpu)
			tick_do_update_jiffies64
				do_timer(++ticks)


	==============================================================================================================

	clockevents_config_and_register
		clockevents_config(dev, freq);
		clockevents_register_device(dev);
			clockevents_do_notify(CLOCK_EVT_NOTIFY_ADD, dev);
			clockevents_notify_released();

	tick_notify
		case CLOCK_EVT_NOTIFY_ADD:
			tick_check_new_device // 이전 디바이스(clock_event_device)를 해제하고, 새로운 디바이스를 등록한다.





	ktime_get() : ktime_t (ns resolution)을 받아온다. wall_to_monotonic

	timerqueue : expires 기준으로 rb_tree로 구성되어 있다.

	struct hrtimer_cpu_base - the per cpu clock bases

		hrtimer_bases라는 변수명으로 percpu별 자료구조를 가진다.
		    DEFINE_PER_CPU(struct hrtimer_cpu_base, hrtimer_bases)
		이 percpu 구조체를 선언부에 hrtimer_clock_base 라는 구조체 배열이 선언되어 있다.

		hrtimer_cpu_base
		++++++++++++++++++++++++++++++++
		+ lock                     <—— + - lock protecting the base and associated clock bases and timers
		+ active_bases                 +
		+ …                            +
		+   +——————————————————+   <—— + — struct hrtimer_clock_base [HRTIMER_MAX_CLOCK_BASES]
		+   +     MONOTOMIC    +       +
		+   +——————————————————+       +
		+   +     REALTIME     +       +
		+   +——————————————————+       +
		+   +     BOOTTIME     +       +
		+   +——————————————————+       +
		++++++++++++++++++++++++++++++++

		hrtimer_cpu_base		// cpu개수만큼 반복
		++++++++++++++++++++++++++++++++
		…



	hrtimer_clock_base - the timer base for a specific clock


	Q. raise_softirq_irqoff 할 때 ksoftirqd가 자고 있을 때는 pending시키고 깨우는데, 깨어 있을 때는?
		한 번 훑고 지나간 다음 다시 돌린다.




	tick_setup_periodic
		tick_set_periodic_handler(dev, broadcast);

	tick_handle_periodic
		tick_periodic
			if (tick_do_timer_cpu == cpu) {
				do_timer(1)



2014.11.22
	static struct clock_event_device sp804_clockevent




	* putback_lru_page 호출하는 곳
		putback_lru_pages
		shrink_page_list
		putback_inactive_pages
		shrink_active_list
		
	*
	arm_dma_alloc
		dma_alloc_from_coherent
		__dma_alloc
			__alloc_from_contiguous
				dma_alloc_from_contiguous
					alloc_contig_range
						__alloc_contig_migrate_range
							putback_lru_pages


	http://linux-mm.org/PageReplacementDesign
	http://studyfoss.egloos.com/viewer/5512112


2014.11.29
	* tick_setup_device : tick device에 새로운 clock event device를 등록한다.
		if (tick_do_timer_cpu == TICK_DO_TIMER_BOOT) { : 초기값이라면
			tick_next_period = ktime_get();
			tick_period = ktime_set(0, NSEC_PER_SEC / HZ);

	* tick_periodic : tick_next_period는 초기값 0부터 tick_period만큼 누적시킨 값. 처음 tick_setup_device 호출되었을 때.
		if (tick_do_timer_cpu == TICK_DO_TIMER_BOOT) {
			tick_next_period = ktime_add(tick_next_period, tick_period);

	* tick_init_jiffy_update : last_jiffies_update의 초기값은 tick_next_period
		last_jiffies_update = tick_next_period;



	timekeeping_init();	// timekeeper init
	time_init();		// v2m_timer_init


	tick_setup_device
		tick_device_uses_broadcast



	분석…
	hrtimer_switch_to_hres
		tick_setup_sched_timer
			hrtimer_start_expires
				hrtimer_start_range_ns

2014.12.06

	NO_HZ => tick이 항상 periodic하게 발생하지 않는다.
	HRTIMER => 

	no_hz에서 다음 주기를 바꿔주는 부분?
	no_hz인 경우라도 하는 일정 주기로 update가 되어야 한다.

	oneshot

	모든 core를 다 죽였는데, 그렇다면 jiffies를 마지막으로 

	* cpu 하나는 남아서 jiffies를 update 한다.
	core 중 하나는 idle(WFI)상태를 깨워줄 수 있어야 한다.

	cpu hotplug online/offline에서 ARM은 0번은 끌 수 없다.

	* cpu_idle 분석할 내용이 많다.


	hrtimer_interrupt
	tick_nohz_handler	; nohz timer interrupt handler for low res.
	

	* softirq
		raise_softirq는 pending만 시켜둔다.
		__do_softirq에서 

	irq_exit()
		if (!in_interrupt() && local_softirq_pending())
			invoke_softirq();


	* 아래 메시지는 어디서? (arch/arm/mm/fault.c)
	“Unable to handle kernel paging request at virtual address …”




2014.12.13
	persistent_clock?
	boot_clock?

	PTP : The Precision Time Protocol is a protocol used to synchronize clocks throughout a computer network.

	CLOCK_REALTIME : xtime에 사용. The xtime variable stores the current time and date (wallcloc k time. 1970년 이후로 몇 초 지났는지)
	CLOCK_MONOTOMIC : 단조증가


	* The common Clk Framework
	  https://www.kernel.org/doc/Documentation/clk.txt
	  http://elinux.org/images/b/b8/Elc2013_Clement.pdf
	

	struct fixed_rate
	+—————————————————————————————+
	|                             |	
	| struct clk_hw               |
	| +————————————————————————+  |
	| | struct clk *           |  |
	| | struct clk_init_data * |  |
	| +————————————————————————+  |
	| fixed_reate                 |
	|                             |
	| flags                       |
	+—————————————————————————————+

	v2m_clk_init
		clk = clk_register_fixed_rate(..)
		clk_register_clkdev(clk, …)


	drivers/clk/clkdev.c
	include/linux/clk-private.h


	arch/arm/common/timer-sp.c: sp804_get_clock_rate
		clk_get_sys(“sp804”, name);
	arch/arm/kernel/smp_twd.c : twd_get_clock
		clk_get_sys(“smp_twd”, NULL);

	v2m_clk_init
		clk_register_fixed_rate
		v2m_osc_register


2014.12.20
	get_slab에서 size 0을 요청하면 ZERO_SIZE_PTR이 리턴된다. NULL은 아니다.

	clk_register_fixed_rate : clk 구조체를 생성하고 hierarchy 구성. parent가 바뀌면 그 child까지 변경된다.
	clk_register_clkdev     : clk_lookup을 위한 구조체를 clk를 받아 생성하고, 전역 리스트에 등록한다.
		clk_find는 dev_id, con_id라는 문자열로 이루어진다.


2014.12.27

	Documentation/timers/timekeeping.txt

	clocksource
	clockevent : Clock events manages and distributes clock events and coordinates the use of clock event handling functions.
        	클럭이벤트는 클럭 이벤트를 관리하고 분배하며, 클럭 이벤트 핸들링 함수를 사용해 조정한다.
	clock_event_device

	sched_clock


	*** Hrtimers and Beyond: Transforming the Linux Time Subsystems
	https://www.kernel.org/doc/ols/2006/ols2006v1-pages-333-346.pdf

	OS에서 Clock과 관련된 서비스
	- time keeping
	- clock synchronization
	- time-of-day representation
	- next event interrupt scheduling
	- process and in-kernel timers
	- process accounting
	- process profiling

	hardware device : 클럭 소스들을 공급할 수 있으며, 특성은 하드웨어마다 다르다.



	*** The common clock framework

	clk_get
	clk_get_sys



	setup_irq 중간에 나온 bus_lock?



2015.01.03

	qemu로 확인해 보면
	# dmesg | grep -i clock
	sched_clock: 32 bits at 24MHz, resolution 41ns, wraps every 178956ms
	smp_twd: clock not found: -2
	Switching to clocksource v2m-timer1		// v2m_sp804_init에서 sp804_clocksource_init으로 클럭소스 등록 (이후 jiffies도 clocksource로 등록)
	rtc-pl031 mb:rtc: setting system clock to 2015-01-03 06:18:37 UTC (1420265917)

	# cat /sys/devices/system/clocksource/clocksource0/current_clocksource 
	v2m-timer1


	* Documentation/timers/timekeeping.txt

	     14 To provide timekeeping for your platform, the “clock source” provides
	     15 the basic timeline, whereas “clock events” shoot interrupts on certain points
	     16 on this timeline, providing facilities such as high-resolution timers.
	     17 “sched_clock()” is used for scheduling and timestamping, and delay timers
	     18 provide an accurate delay source using hardware counters.


	* v2m clocksource 등록 : rating을 함께 전달해 높은 순서대로 리스트(clocksource_list)에 추가한다.
		clocksource_mmio_init
			clocksource_register_hz
				__clocksource_register_scale
					__clocksource_updatefreq_scale(cs, scale, freq);

					MUTEX_LOCK
					clocksource_enqueue
					clocksource_enqueue_watchdog
					clocksource_select
					MUTEX_UNLOCK


2015.01.10
	arch/arm/Kconfig의 HOTPLUG_CPU
	    => sys/devices/system/cpu


	#define get_cpu()       ({ preempt_disable(); smp_processor_id(); })
	#define put_cpu()       preempt_enable()


	kswapd
		balance_pgdat


	zone
		lruvec
			lists[NR_LRU_LISTS]		// add_page_to_lru_list. page->lru가 여기 추가될 때만 flag 속성의 PG_lru가 설정된다.

		pageset (struct per_cpu_pageset)	// __percpu
			pcp (struct per_cpu_pages)
				lists[MIGRATE_PCPTYPES]	// list의 앞은 hot, 끝은 cold. free_hot_cold_page에 의해 추가됨. order=0짜리 페이지들.



	* 별도로 percpu로 존재하는 lru_add_pvecs.
	  pagevec 중 lru 추가/삭제용 cache.
	static DEFINE_PER_CPU(struct pagevec[NR_LRU_LISTS], lru_add_pvecs);
	static DEFINE_PER_CPU(struct pagevec, lru_rotate_pvecs);
	static DEFINE_PER_CPU(struct pagevec, lru_deactivate_pvecs);

		__lru_cache_add 에 의해 lru cache에 등록됨.



	buffered_rmqueue
		if (order == 0)
			list = pcp->lists[migratetype];
			rmqueue_bulk (order = 0)	// pcp->lists[migratetype]에서 가져오는데, 만약 비어 있다면 buddy로부터 받아와 채워놓는다.
		else
			__rmqueue (order)
		

	* percpu 변수 선언하고 추가/삭제 해보자
	* waitqueue


	* lruvec의 lru 리스트에 추가
	lru_add_drain					// cpu의 pagevec에서 page를 비워 zone의 lruvec에 추가한다.
		lru_add_drain_cpu
			__pagevec_lru_add
				__pagevec_lru_add_fn
					add_page_to_lru_list
			activate_page_drain(cpu)	// activate 시켜 zone의 lru list에 등록한다.
				__activate_page
					add_page_to_lru_list


2015.01.17
	vexpress
		CONFIG_PLAT_VERSATILE=y


	* task_struct와 thread_info는 1:1 관계
		task_struct 선언위치 : include/linux/sched.h
			kmem_cache_alloc으로 할당
		thread_info 선언위치 : arch/arm/include/asm/thread_info.h
			.stack을 위해 공간을 할당받고, overlay해 사용된다.

	* thread_info의 cpu에 언제 현재 수행 중인 cpu번호를 넣는 것인가?
		smp_processor_id는 thread_info에서 cpu번호를 가져오는데, 여기에서 궁금증 시작

		# define smp_processor_id() raw_smp_processor_id()
		#define raw_smp_processor_id() (current_thread_info()->cpu)

		kernel/sched/sched.h에서
		set_task_cpu
		init_idle
			__set_task_cpu
				task_thread_info(p)->cpu = cpu;
	* cpu의 rq에 idle task를 가리키는 포인터가 존재한다.
	

	platform_smp_prepare_cpus
		v2m_flags_set(virt_to_phys(versatile_secondary_startup));	// 다른 코어가 깨어났을 때 수행할 코드 주소.
			// when pen released, 
			secondary_startup


	start_kernel
		sched_init
			init_idle(current, smp_processor_id());
				rq->curr = rq->idle = idle;
			#ifdef CONFIG_SMP
			idle_thread_set_boot_cpu();			// percpu 변수에 넣어준 부분
			#endif
				per_cpu(idle_threads, smp_processor_id()) = current;

	kernel_init
		smp_init
			idle_threads_init				// idle_threads를 초기화 한다.
				idle_init(cpu);				// boot_cpu가 아닌 것들에 대해서만.
					tsk = fork_idle(cpu);
						copy_process( …, init_struct_pid, …)	// struct 구조체 복사
						init_idle_pids(task->pids);
						init_idle(task, cpu);	// 
					per_cpu(idle_threads, cpu) = tsk; // percpu idle_threads로 tsk를 지정
			cpu_up(cpu)
				_cpu_up(cpu, tasks_frozen = 0)
					idle = idle_thread_get(cpu)	// idle_init에서 넣어둔 idle_threads를 읽어온다.
						tsk = per_cpu(idle_threads, cpu);	// idle_threads로 지정한 tsk를 받아와
						init_idle (tsk, cpu);	// 해당 cpu의 idle task로 지정한다.
							__set_task_cpu	// cpu 번호를 stack의 cpu에 넣어줌.
					__cpu_up(cpu, idle)		// secondary_data 초기화 (.stack, .pgdir, .swapper_pg_dir)
						boot_secondary(cpu, idle)	// pen_release 값을 써준다.
							write_pen_release(cpu_logical_map(cpu))
							gic_raise_softirq(cpumask_of(cpu), 0)


	copy_process
		p = dup_task_struct(current);
			ti = alloc_thread_info_node(tsk, node);		// thread_info를 위한 메모리 공간이 할당된다. task_struct은 kmem_cache_alloc으로 할당받는데, 왜?
			err = arch_dup_task_struct(tsk, orig);
			tsk->stack = ti;
			setup_thread_stack(tsk, orig);
		…
		copy_thread()


	* pen_release

		platsmp.c: platform_smp_prepare_cpus 에서 soft interrupt를 받으면 이 함수로 이동한다.
		versatile_secondary_startup				// pen_release에 자기 cpu가 올 때까지 대기한다.
			secondary_startup				// __secondary_data를 읽어온다.
				#PROCINFO_INITFUNC			// __v7_ca9mp_setup
				__enable_mmu				// r4 => TTBR0 ; __secondary_data.pgdir
					__turn_mmu_on
						__secondary_switched
							secondary_start_kernel
								…
								cpu_switch_mm(mm->pgd, mm);
								…
								cpu_init
								platform_secondary_init
									gic_secondary_init(0);
									write_pen_release(-1);	// pen_release를 푼다.
								…
								cpu_idle




	* TLS
		멀티스레드 어플리케이션에서 동일한 메모리 공간을 공유하는 (주로 전역변수) 프로세서의 스레드들은
		때때로 스레드마다 유일한 데이터를 저장해야 할 필요가 있다. errno가 대표적인 예이다.
		Cortex-A 시리즈로 오기 전까지, ARM은 TLS를 지원하지 않았으므로 리눅스에서 에뮬레이션 해주었다.

		arch/arm/asm

	* thread_info 관련 함수/매크로
		arch/arm/include/asm/thread_info.h

		current_thread_info

		thread_saved_pc(tsk)	<- stacktrace 등에서 사용
		thread_saved_sp(tsk)
		thread_saved_fp(tsk)

		unwind_backtrace로 이전 데이터의 stack 내용을 출력할 때 사용된다.
		frame.sp = thread_saved_sp(tsk);

	* 현재 thread를 sp를 통해 접근해 얻어 오는 방법.
		sp가 가리키는 stack의 낮은 주소에 thread_info가 overlay 되어 있고,
		이 thread_info에서 task라는 포인터로 task_struct를 가리키고 있다.

		#define current (get_current())
		get_current
			return current_thread_info()->task;
				// current_thread_info는
				// register unsigned long sp asm ("sp");
				// return (struct thread_info *)(sp & ~(THREAD_SIZE - 1));

		문맥교환시 sp 역시 변경된다.
		__schedule
			context_switch
				switch_to
					__switch_to		// 두 task 사이의 문맥 전환 함수. register를 교환한다. sp 포함.

	* arm_syscall

	* ACPS
		Table 6.1. APCS registers
		Register	APCS name	APCS role
		r0	a1	argument 1/scratch register/result
		r1	a2	argument 2/scratch register/result
		r2	a3	argument 3/scratch register/result
		r3	a4	argument 4/scratch register/result
		r4	v1	register variable
		r5	v2	register variable
		r6	v3	register variable
		r7	v4	register variable
		r8	v5	register variable
		r9	sb/v6	static base/register variable
		r10	sl/v7	stack limit/stack chunk handle/register variable
		r11	fp/v8	frame pointer/register variable
		r12	ip	scratch register/new -sb in inter-link-unit calls
		r13	sp	lower end of the current stack frame
		r14	lr	link register/scratch register
		r15	pc	program counter


2015.01.24
2015.01.31
	* BogoMIPS (lpj base로 계산한다)

	calibrate_delay_converge


	* 한 jiffies 내에서 얼마만큼의 연산(여기서는 delay)을 처리할 수 있는지 봐야하기 때문에 다음 지피가 시작될 때까지 대기한다.
		tick = jiffies;
		while (tick == jiffies) ;
		tick = jiffies;


	[1단계] trial 단위로 delay를 수행하며 tick이 변하지 않는 최대 tiral 위치를 찾아낸다.

	* 밴드가 이동할 때마다 trial 수는  2배씩 증가하고, trial 내의 delay는 밴드를 따라간다.
		o  : delay 하나 (lpj 단위)
		[] : trial 하나

	band
        0    1    2    3    4 ..
            [o]  [oo] [ooo]
            [o]  [oo] [ooo]
	         [oo] [ooo]
	         [oo] [ooo]
	              [ooo]
	              [ooo] <- tick이 넘어가면 밴드 내의 특정 trial까지 수행한 상태이다.
	              [ooo]
	              [ooo]


	* 나머지 부분을 찾기 위해, 최고정밀도에 도달할 때까지 정밀도를 2배씩 높여가며 lpj에 누적시킨다.
	


2015.02.07

	mm_rmap

	mmap_init : vm_committed_as 0으로 초기화

	overcommit : Documentation/vm/overcommit-accounting
		0 - (Default) Heuristic overcommit handling.
		1 - Always overcommit.
		2 - Don't overcommit.


2015.02.14

	sector => 물리적 addressing이 가능한 최소 단위.
	sector : block = 1~N : 1

	block <= PAGE
	block : buffer = 1 : 1

	buffer head => 버퍼 디스크립터

	fs/block_dev.c를 보면 두 개의 operations가 있다.

	
	* address_space_operation : 


static const struct address_space_operations def_blk_aops = {
    .readpage   = blkdev_readpage,
    .writepage  = blkdev_writepage,
    .write_begin    = blkdev_write_begin,
    .write_end  = blkdev_write_end,
    .writepages = generic_writepages,
    .releasepage    = blkdev_releasepage,
    .direct_IO  = blkdev_direct_IO,
};

const struct file_operations def_blk_fops = {
    .open       = blkdev_open,
    .release    = blkdev_close,
    .llseek     = block_llseek,
    .read       = do_sync_read,
    .write      = do_sync_write,
    .aio_read   = generic_file_aio_read,
    .aio_write  = blkdev_aio_write,
    .mmap       = generic_file_mmap,
    .fsync      = blkdev_fsync,
    .unlocked_ioctl = block_ioctl,
#ifdef CONFIG_COMPAT
    .compat_ioctl   = compat_blkdev_ioctl,
#endif
    .splice_read    = generic_file_splice_read,
    .splice_write   = generic_file_splice_write,
};



	파일시스템마운트
	https://www.linux.co.kr/home2/board/subbs/board.php?bo_table=lecture&wr_id=1644

	address_space는 page cache를 구현하는, 아주 중요한 역할을 하는 구조체이다.
	또한 실제로 파일시스템에서 블록을 읽기 위한 기능을 구현하는 address_space_operations 구조체를 포함하기도 한다. 

	file_operations 구조체는 응용 프로그래머들이 일반적으로 사용하는 open, read, write, close, ioctl, mmap 등과 연관되는 함수이다.
	일반적으로 file_operations의 함수들은 최종적으로 address_space_operations의 함수들을 호출해 실제적으로 block device에서 페이지들을 읽게 된다.


	Professional Linux Kernel Architecture



	config_keys, config_security
	credentials


	지연된 작업
		* tasklet   : 
		* workqueue : 

	tasklet : softirq에 기반한 bottom half 매커니즘. include/linux/interrupt.h 참고.

		DECLARE_TASKLET()
		tasklet_handler : softirq context에서 수행되며, 휴면되지 않는다.
		tasklet_schedule : tasklet을 스케쥴(등록)하는 함수
			__tasklet_schedule
				로컬 인터럽트를 막은 상태에서 raise_softirq_irqoff로 호출.
				raise_softirq_irqoff는 해당 softirq를 pending 시키고, 인터럽트 상황이 아니라면 wakeup_softirqd를 호출한다.
			ksoftirqd는 core별로 하나씩 동작하는 thread.

		tasklet_action : tasklet softirq가 펜딩되면 호출되는 action

	softirq
		* ksoftirqd는 core마다 하나씩 생성.
		* 우선순위에 따라 번호가 주어지고, tasklet도 그 중 하나.
		* 

		* invoke_softirq
			호출지점 : irq_exit

		* __do_softirq 호출위치 : do_softirq, invoke_softirq, run_ksoftirqd
			do_softirq 호출지점 : 

		__do_softirq는 __local_bh_disable을 호출한 상태에서, local interrupt를 활성화한 상태로 진행한다.


	/* 이 순서가 우선순위로, __do_softirq에서 우선순위 순으로 작업을 실행한다. */
	enum
	{
	    HI_SOFTIRQ=0,
	    TIMER_SOFTIRQ,
	    NET_TX_SOFTIRQ,
	    NET_RX_SOFTIRQ,
	    BLOCK_SOFTIRQ,
	    BLOCK_IOPOLL_SOFTIRQ,
	    TASKLET_SOFTIRQ,
	    SCHED_SOFTIRQ,
	    HRTIMER_SOFTIRQ,
	    RCU_SOFTIRQ,    /* Preferable RCU should always be the last softirq */

	    NR_SOFTIRQS
	};



2015.02.21

	tasklet_trylock(), tasklet_unlock()
		: TASKLET_STATE_RUN을 검사한다.


	tasklet_disable(), tasklet_enable()
		: count, 즉 disable count를 두고 tasklet의 실행을 막는다.


	tasklet_vec은 percpu로 존재한다.



	example) fs/proc/cpuinfo.c

	file_operations
		.open
		.read
		.llseek
		.release

	fs/seq_file.c
		seq_open
		seq_read
		seq_lseek
		seq_printf

	seq_open시 seq_operations 구조체를 지정한다.
		seq_operations 를 드라이버 개발자가 구현해야 하는 operations.





	GFP_ATOMIC	!(__GFP_WAIT) && (__GFP_HIGH)
		interrupt context에서 메모리 할당을 위해 사용되는 flag. ALLOC_HIGH로 할당 요청이 되고, 할당이 불가능하다 할지라도 sleep 되지 않고 바로 리턴된다.

		(__GFP_HIGH) == (ALLOC_HIGH)
		=> __zone_watermark_ok에서 watermark 기준치가 낮게 설정된다. 따라서 check를 통과할 가능성이 높아진다.





	struct percpu_counter {
		raw_spinlock_t lock;
		s64 count;
		s32 __percpu *counters;
	};


	ida & idr
	http://studyfoss.egloos.com/5187192
	 : ida는 id 할당만을 받고 포인터 매핑은 하지 않는다. ida는 layr[0]의 ary에 독자적인 bitmap에 대한 포인터를 저장한다.

	mnt_id를 어디서 사용하는가? fhandle

	fhandle
		name대신 handle을 쓴다.
		name_to_handle_at : convert name to handle

		Open by handle
		http://lwn.net/Articles/375888/


	sysfs_init부터 … depth가 깊어진다.




	[address space]
		page -> 커널이 물리적 메모리를 관리하기 위해 사용하는 단위


	inode <-> address_space 1:1 매핑

	여기서 address_space는 


	- page cache 는 struct address_space 구조체로 관리됩니다.
	- 보통 inode에 들어 있는데요, i_mapping 변수 입니다.
	- struct address_space 구조체의 page_tree 를 따라가시면 현재 page cache 에서 캐쉬하고 있는 각 page 를 알수 있습니다. (따라가는 부분은 linux 소스 코드를 확인해 보세요)
	- 즉, struct page 구조체 정보를 알수 있는데요, struct page 구조체 정보에서 실제 물리주소 정보를 알아내실수 있을듯 합니다.



2015.02.28

	VFS
	 - 커널에서 파일시스템(디렉토리 및 파일 억세스)을 다룰 때 사용되는 컴포넌트이다.
	 - 많은 파일시스템의 공통 작업을 추상화해 놓은 레이어.
	 - 파일 관련 시스템콜을 통해 단일 인터페이스를 유저에게 제공한다.

		내부적으로 dcache와 inode cache를 유지한다.
	 : http://haifux.org/lectures/119/linux-2.4-vfs/linux-2.4-vfs.html


	* page cache
	 : The page cache caches pages of files to optimize file I/O.

	* buffer cache
	 : The buffer cache caches disk blocks to optimize block I/O.


	* the superblock object
	 : 마운트 된 파일 시스템에 관한 정보를 저장합니다. 디스크 기반 파일 시스템의 경우, 이 개체는 일반적으로 디스크에 저장된 파일 시스템의 제어 블록에 대응한다.

	* the inode object
	 : 특정 파일에 대한 일반적인 정보를 저장한다.
	   디스크 기반 파일 시스템의 경우(그 외 가상 파일시스템, 네트워크 파일시스템 등), 이 개체는 일반적으로 디스크에 저장된 파일 제어 블록에 대응한다.
	   각 아이노드 객체는 고유의 파일 시스템 내에서 파일을 식별하는 아이 노드 번호와 연관되어 있습니다.

	   파일이 생성될 때 만들어진다. dentry와 달리 디스크에 존재한다.

	* inode cache
	 : cache of "inode" objects, used to represent files and directories on the file systems.

	* dcache
	 : cache of "dentry" objects, used to translate paths to inodes.
	   해당 파일과 디렉토리 엔트리의 링크에 대한 정보를 저장 (즉, 파일의 특정 이름이다). 각각의 디스크 기반 파일 시스템에 저장 디스크에 자신의 특별한 방식으로 이 정보를 제공합니다.

	   디렉토리 내의 파일 이름은 디스크에 저장되어 있지만, 성능 향상을 위해 메모리에 저장한다.

	   dcache는 부모 dentry와 파일 이름을 키로 하는 hash table로 구현되어 있으며
	   시스템의 가용 메모리 크기에 따라 동적으로 크기를 조정하기 위해 LRU 리스트를 별도로 유지한다.

	   dcache는 이름을 통해 파일에 접근하는 (보통 path lookup 혹은 path walk라고 한다) 시스템 콜(open, access, stat, chmod, ...)의 성능에 많은 영향을 미치게 된다.


	http://www.quora.com/Linux-Kernel/What-is-the-major-difference-between-the-buffer-cache-and-the-page-cache

	* dentry와 inode cache 관계
	* file table과 file descriptor 관계



2015.03.07
	* file_system_type은 “sysfs”, “ext4”와 같은 시스템에 유일한 filesystem에 대한 자료구조이다.
	* superblock은 파티션마다 하나씩 존재

	* superblock은 type이라는 포인터로 file_system_type을 가리킨다.	
	  file_system_type의 fs_supers 리스트에는 연결된 superblock 리스트를 가리킨다.

	per-sb shrinker???



	vfs_caches_init
		dcache_init
		inode_init
		files_init
		mnt_init
			init_rwsem
			kmem_cache_create
			__get_free_page
			sysfs_init				// 
			kobject_create_and_add
			init_rootfs
			init_mount_tree				// rootfs 마운트
		bdev_cache_init
			kmem_cache_create
			register_filesystem
			kern_mount = kern_mount_data
			blockdev_superblock = bd_mnt->mnt_sb;	// for writeback
		chrdev_init


	sysfs_init
		kern_mount = kern_mount_data
			vfs_kern_mount
				mount_fs
					sysfs_mount		// struct file_system_type의 .mount 콜백 호출됨
						sget		// here
						sysfs_fill_super
						dget

	alloc_super



2015.03.14


	wait_table은 zone에 포함.
	bit_waitqueue는 왜 이 wait_table에 종속되게 설계 되었을까?

	zone_wait_table_init
		zone의 wait_table 초기화

	kernel/wait.c

	io_schedule()

	virt_to_page
	page_zone


	wait_table, wait_table_bits, and wait_table_hash_nr_entries implement a wait queue for processes waiting for a page to become available. While the details of this mechanism are shown in Chapter 14, the intuitive notion holds pretty well: Processes queue up in a line to wait for some condition. When this condition becomes true, they are notified by the kernel and can resume their work.



2015.03.21


	sysfs_mount
		sysfs_fill_super		// sget에 의해 새로 생성된 sb인 경우, sb의 정보를 채워 넣는다.
			sysfs_get_inode
				iget_locked	// ino로 inode를 찾아 오브젝트를 리턴하는데, 존재하지 않는다면 검색용으로 받은 inode 번호로 inode를 할당하고 i_state에 I_NEW를 리턴한다. 나머지 정보는 호출자가 채워야 한다.
			d_make_root		// root_inode를 받아 이 inode를 위한 dentry를 할당받고 초기화해 리턴한다.
				__d_alloc()	// 
				d_instantiate()	// __d_alloc이 성공했다면 inode 정보를 dentry에 채운다.
				



	Step by Step 커널 프로그래밍 강좌⑤ 파일시스템마운트
	Step by Step 커널 프로그래밍 강좌⑥ 파일시스템마운트

	Professional Linux Kernel Architecture. Ch.8 VFS

	/usr/bin/emacs => ‘/‘ -> ‘usr’ -> ‘bin’ -> ‘emacs’

	1. root directory부터 search 시작.


	struct page 의 mapping 
		file->f_dentry->d_inode->i_mapping
		

2015.03.28

[freestyle@f17 sys]$ stat /sys
  File: `/sys'
  Size: 0               Blocks: 0          IO Block: 4096   디렉토리
Device: eh/14d  Inode: 1           Links: 13
Access: (0555/dr-xr-xr-x)  Uid: (    0/    root)   Gid: (    0/    root)
Access: 2015-03-28 15:43:09.877767524 +0900
Modify: 2014-11-22 16:04:58.755999998 +0900
Change: 2014-11-22 16:04:58.755999998 +0900
 Birth: -
	
	__LITTLE_ENDIAN <- 언제 정의되어 추가되나?

	include/linux/seqlock.h의 seqcount


	inode <-> dentry는 1:n 관게.
	inode는 파일 하나당 하나씩 생성. dentry는 여러 경로로 inode에 연결될 수 있다.


	d_make_root 분석 중


	http://egloos.zum.com/studyfoss/v/5469672
	Documentation/filesystems/path-lookup.txt

	Dcache scalability and RCU-walk
		https://lwn.net/Articles/419811/

	rcu-walk
		


	* dcache는 directory-entry (= dentry)의 cache를 말하는 것이다.
	* dcache는 ‘부모 dentry와 파일 이름’을 키로 하는 hash table로 구현되어 있으며
	  시스템의 가용 메모리 크기에 따라 동적으로 크기를 조정하기 위해 LRU 리스트를 별도로 유지한다.

	* 최종 위치까지 path lookup을 하는 과정마다 dcache에서 dentry를 찾고, 이 과정 중에 이미 찾아놓은 경로의 dentry가 해제되지 않도록 하기 위해
	  각 dentry의 ref-count를 증가시키는 방법(ref-walk)을 사용했다.

	  하지만 이렇게 ref-count를 증가시키는 동작이 다른 cpu의 cache를 깨먹는 등 성능에 영향을 많이 미치게 된다.
	  dentry 자체를 수정하지 않고 path lookup을 수행하도록 갱신되었다.
	  항상 사용할 수 있는 방법은 아니고, fast-path에만 허용된다.

	  rcu-walk : path lookup시 경로의 dentry가 모두 dcache에 있다는 가정하에, 전체 단계에 rcu_read_lock/rcu_read_unlock을 둔다.
	  

	lookup_fast
		__d_lookup_rcu


	atomic_dec_and_lock
	lib/dec_and_lock.c	<- include/linux/spinlock.h

	dcache table은 dcache_init_early에서 초기화 한다.
	hlist_bl_head의 array 형태의 table이다. 첫번째 node는 bit lock 속성을 갖고 있고, rcu함수로 보호(include/linux/rculist_bl.h)될 수 있다.




2015.04.04

	from Docu../filesystems/vfs.txt
	———————————————————————————————


	system call로 전달된 파일 이름은, VFS에서 directory entry cache를 검색하는데 사용된다.
	이 dcache는 빠르게 pathname(filename)을 특정 dentry로 전환시켜주는 look-up 매커니즘이다.
	메모리에만 존재하는 객체로, 오직 퍼포먼스를 위해 사용된다.

	pathname으로 dentry를 해석한 다음, VFS는 그 길을 따라 dentry를 만들기 위해 resort 해야 할 수도 있다.
	그리고 inode를 로딩한다.





	from Linux Kernel Development
	——————————————————————————————


	* VFS의 주요 오브젝트 타입
	  - superblock : 특정 마운트된 파일시스템을 표현하는 오브젝트
	  - inode : 특정 파일을 표현하는 오브젝트
	  - dentry : directory entry를 표현하는 오브젝트. 한 경로에서 한 컴포넌트를 표현한다. (마운트 포인트와 최종 파일도 해당)
	  - file : 어떤 프로세스와 연결되어 열린 파일을 표현하는 오브젝트

	* VFS의 operations 오브젝트
	  - super_operations : 커널이 특정 파일시스템에 대해 호출할 수 있는 메소드들의 오브젝트. 예) write_inode(), sync_fs()
	  - inode_operations : 커널이 특정 파일에 대해 호출할 수 있는 메소드들의 오브젝트. 예) create(), link()
	  - dentry_operations : 커널이 특정 디렉토리 엔트리에 대해 호출할 수 있는 메소드들의 오브젝트. 예) d_compare(), d_delete()
	  - file_operations : 어떤 프로세스가 열린 파일에 대해 호출할 수 있는 메소드들의 오브젝트. 예) read(), write()

	* VFS의 다른 오브젝트
	  - file_system_type : 등록된 파일시스템에 대한 서술과 캐퍼블리티 정보를 나타낸다.
	  - vfsmount : 마운트 위치와 마운트 플래그 등 마운트 포인트 정보를 나타낸다.
	  - fs_struct, file : 프로세스와 연관된 프로세스별 구조체로 각각 파일시스템과 파일에 대한 정보를 나타낸다.

	* dcache
	  - dentry는 한 경로에서 각 컴포넌트마다 존재하는 자료구조이다.
	    경로를 찾기 위해 매번 각 단계의 dentry를 조사해 경로를 찾는 것은 지극히 효율성이 낮다.
	    따라서 커널은 dcache 상에 dentry 오브젝트들을 캐시 시킨다.
	  - dcache는 세 파트로 구성된다.
	    Lists of “used” dentries - inode의 i_dentry 필드에 링크. (dentry의 d_alias로 연결)
	    A doubly linked “least recently used” list of unused and negative dentry objects. superblock의 s_dentry_lru에 링크. (dentry의 d_lru로 연결)
	    A hash table and hashing function used to quickly resolve a given path into the associated dentry object. dentry_hashtable에 링크.
	        (dentry의 d_hash로 연결)









	dentry_string_cmp
		load_unaligned_zeropad


	do_filep_open
		path_openat
			link_path_walk
				walk_component
					lookup_fast
						__d_lookup_rcu


	up_write 분석
		include/linux/rwsem-spinlock.h



	… sysfs는 ida를 언제 사용하나?




2015.04.11

	rootfs가 먼저 호출, init이 호출된 후에 busybox의 init이 rcS스크립트 실행

	// busybox 생성시 사용
	$ cat etc/init.d/rcS
	#!/bin/sh
	mount -t proc none /proc
	mount -t sysfs none /sys
	/sbin/mdev -s

	qemu에서 initrd로 주어진 옵션에 의해 parse_tag_initrd2이 호출됨.

	* img mount command
	bzcat /boot/initramfs-2.6.32-279.el6.i686.img > $HOME/initramfs-2.6.32-279.el6.i686.cpio
	cd $HOME
	mkdir initramfs
	cd initramfs
	cpio -vid < ../initramfs-2.6.32-279.el6.i686.cpio


	timekeeper 분석..
	current_kernel_time



2015.04.18

	#define CURRENT_TIME        (current_kernel_time())
	#define CURRENT_TIME_SEC    ((struct timespec) { get_seconds(), 0 })

	2014.11.1, 2014.12.27 자료 참고.

	struct timekeeper {
	}

	ktime_get
		timekeeping_get_ns


	do_timer
		update_wall_time
			accumulate_nsecs_to_secs



	sysfs_alloc_ino : sysfs용 ida로부터 정수값을 할당받는다.

	sysfs_dirent의  s_bin_attr. 용도는?

	case SYSFS_KOBJ_BIN_ATTR:
	sysfs_create_bin_file


	kobject 인터페이스 함수
	kobject_create_and_add(name, parent)
		mnt_init()에서 kobject_create_add(“fs”, NULL);


	* The Linux Device Model 공부할 것.
		kobject_uevent  - notify userspace by sending an uevent


	살펴본 file_system_type. .name, .mount, .kill_sb는 정의하고 있다.
		- sysfs
		- rootfs
		- ramfs (아직 보진 않았지만 rootfs 바로 위에 있음)

	* ida_remove 주석 달기

	lib/parser.c : match_token, match_int

	include/linux/stat.h
		S_ISUID
	


2015.04.25

	get_next_ino

	init_cred 언제 초기화 되나?
		https://www.kernel.org/doc/Documentation/security/credentials.txt

	vmscan 정리하기.

	bdi_destroy 주석 달기

	fs->owner 는 module *인데, 이 초기화가 어떻게 이뤄지나?

	mntput 주석 달기

	nsproxy - namespace



	alloc_vfsmnt()는 struct mount를 생성하고 초기화 한다. struct vfsmnt가 struct mount 내에 포함되어 있기 때문이다.

	// mnt_pcp는 percpu 포인터
	생성: mnt->mnt_pcp = alloc_percpu(struct mnt_pcp);
	접근: per_cpu_ptr(mnt->mnt_pcp, cpu)

	#ifdef CONFIG_SMP
	this_cpu_add(mnt->mnt_pcp->mnt_count, n);
	#endif



2015.05.02

	big-reader lock. kernel에서는 lglock.c


	init_mount_tree
		create_mnt_ns

		set_fs_pwd
		set_fs_root

	d_make_root ; root inode를 받아 dentry를 할당받고 설정해 리턴한다.
		__d_alloc	; dentry alloc
		d_instantiate	; dentry에 inode 정보를 채워 인스턴스화 시킨다.

	sysfs -> sysfs_mount
	ramfs/rootfs -> ramfs_mount -> mount_nodev
	bdev -> bd_mount -> pseudo_mount


	flex_proportion



2015.05.09

	각 filesystem별로 독자적인 MAGIC NUMBER가 존재한다.
		VFS 공통 ops정보를 채워야 한다.

	sysfs
		sysfs_mount - sysfs_fill_super

	rootfs/ramfs
		rootfs_mount/ramfs_mount - mount_nodev - ramfs_fill_super

	procfs
		proc_mount - proc_fill_super


	XXX_fill_super류의 함수 : superblock 자체의 정보도 채우고, root inode에 해당하는 dentry를 받아와 저장한다.
		이 함수에서 mount시 제공된 옵션을 ,를 기준으로 파싱해 처리한다.

	mount시 제공되는 옵션을 처리하기 위해 match_table_t를 옵션 처리 함수와 더불어 정의하고 있다.
	procfs의 경우, match_table과 proc_parse_options를 정의한다.
	ramfs의 경우, match_table과 ramfs_parse_options를 정의한다.



	pid_namespace

	struct pid {
		/* Try to keep pid_chain in the same cacheline as nr for find_vpid */
		int nr;
		struct pid_namespace *ns;
		struct hlist_node pid_chain;	// hash list로 연결하고 싶은 자료구조.
	};

	* hash table은 hlist_head 배열로 이루어 진다. 각 hlist_head를 연결하기 위한 hlist_node가 있는데, 이 hlist_node를 포함하는 구조체가 실제 관리하고자 하는 데이터이다.



	* struct proc_dir_entry와 struct proc_inode를 설명해보자.

	* struct pernet ???


	#################
	  pid_namespace
	#################

	* Professional Linux Kernel Architecture
	    Figure 2-5: Overview of data structures used to implement a namespace-aware representation of IDs.
	* [Linux] PID 관리
	    http://studyfoss.egloos.com/5242243

	/* pid_namespace는 tree 형태로 계층구조로 존재한다. 각 namespace는 몇 번째 레벨에 속하는지 level 번호가 존재한다. 관련 api들은 pid_namespace.c에 정의되어 있다. */
	pidmap_init
 
	struct pid_namespace
		struct pidmap pidmap[PIDMAP_ENTRIES];	// namespace에 속하는 pid들을 bitmap으로 관리한다. pidmap_init에서 초기화.
		struct kmem_cache *pid_cachep;
		unsigned int level;
		struct pid_namespace *parent;

	struct pid_namespace init_pid_ns;




	* /proc/sys ==> sysctl
	  struct ctl_table         : 각 sysctl entry. sysctl table은 이 구조체의 배열로 구성된다.
	  struct ctl_node          : rb_node와 ctl_table_header 포인터로 구성된다.

	  struct ctl_table_header  : struct ctl_table 트리를 동적 리스트로 관리하기 위한 자료구조.
	  struct ctl_dir	   : ctl_table_header와 rb root로 구성된다.
	  struct ctl_table_set     : Sysctl tree	
	  struct ctl_table_root    : sysctl table hierarchy의 root

	  struct ctl_path          :

		register_sysctl(paht, table)로 등록하면 ctl_table_header가 리턴된다.


	Professional Linux Kernel Architecture
	    Ch. 10 Filesystems without Persistent Storage



	
2015.05.16
	* 절대경로와 상대경로 파일 찾기
	* bdev 파일시스템 같은 pseudo 파일시스템에서 dentry “bdev:” 경로 찾는 방식?
	


	* 스케쥴 : 리뷰 / 진도
		- 아키텍쳐
			arm, MMU
		- 메모리 할당/해제 (memblock, 버디, 슬랩)

		- 동기화 RCU
		- timer
		- 자료구조 (RB-Tree, radix-tree, idr/ida, hash table)
		- VFS

		- cgroup은 추후 v2로 분석.
		- 그 주 스터디할 내용 관련 chapter와 자료 정리

	* 방법론
		- 함수와 API 위주의 분석



2015.05.23

	include/linux/moduleparam.h

	core_param
	module_param


	Shareable Device
	The TCM region overrides memory type attributes of the MPU and all addresses within the TCM space are treated as Normal, Non-Shared memory.

	Cortex-A series PG
		* Table 9-2 Memory attributes
		  Memory Type		Shareable/Non-shareable		Cacheable

		  Normal		Shareable/Non-shareable		Yes
		  Device		-				No
		  Strongly-ordered	-				No

		* Table 9-3 Memory type and cacheable properties encoding in translation table entry

	The only difference between Device and Strongly-ordered memory is that:
	• A write to Strongly-ordered memory can complete only when it reaches the peripheral or memory component accessed by the write.
	• A write to Device memory is permitted to complete before it reaches the peripheral or memory component accessed by the write.

	System peripherals will almost always be mapped as Device memory.

	Regions of Device memory type can be described using the Shareable attribute.

	On some ARMv6 processors, the Shareable attribute of Device accesses is used to determine which memory interface will be used for the access,
	 with memory accesses to areas marked as Device, Non-Shareable performed using a dedicated interface, the private peripheral port.
	 This mechanism is not used on ARMv7 processors.



	vmap : 페이지를 가상 주소로 연속적인 공간에 매핑한다. struct vm_struct, struct vm_map 자료구조. 어떤 식으로 엮고, 어떤 식으로 찾나?
	get_vm_area_caller()로 vm area를 받아오고, map_vm_area()로 매핑한다.
	map_vm_area는 내부에서 vmap_page_range() 호출.



	sched_class




2015.05.30

	cfs schduler 분석
	http://iloveriver.egloos.com/6117181

	cpu_stopper thread로 실행하는 이유
		=> stop_sched_class로 실행되며, 실행되는 동안 선점불가이다.



2015.06.06

	clockevents_config_and_register


	enable_percpu_irq
		irq_percpu_enable



	* tick_init에서 tick_notifier로  tick_notify가 등록된다.
	* clockevents_register_device : clock event device를 등록한다.
		clockevent_devices 리스트에 추가하고,
		CLOCK_EVT_NOTIFY_ADD notify를 날린다.
		위 tick_notify가 호출된다.

	  broadcast_timer_setup이나 timer_init 함수 등에서 호출된다.

	* 관건은 tick_notify인데, CLOCK_EVT_NOTIFY_ADD에 대해
	  tick_check_new_device를 호출한다.
	  등록된 device가 사용되어야 하는지 판단하는 용도로 사용된다.

	  최종 판정된다면, clockevents_exchange_device(curdev, newdev);를 호출하는데, 
	  현재 등록된 디바이스를 list_add(&old->list, &clockevents_released)에 등록시킨다.

	* 이상한 것은 clockevents_released에 등록해 두는 것인데, 



2015.06.13


	start_kernel
		time_init
			v2m_timer_init
				v2m_sp804_init
					sp804_clockevents_init
						clockevents_config_and_register
							clockevents_register_device
								clockevents_notify_released

	위 순서로 처음 v2m_timer가 등록.
	다음 percpu_timer_setup에서 twd_timer_setup에 의해 “local_timer”가 4번 등록.

	v2m_timer_init



	include/asm-generic/vmlinux.lds.h

	do_early_param
		__setup_start ~ __setup_end		// 섹션의 함수 실행		
	do_pre_smp_initcalls
		__initcall_start ~ __initcall0_start	// // early_initcall



2015.06.20

	platform_smp_prepare_cpus
		v2m_flags_set(virt_to_phys(versatile_secondary_startup));	// (headsmp.S) v2m register에 secondary CPU를 위한 entry 함수를 기록한다.


	identity mapping
		http://lists.kernelnewbies.org/pipermail/kernelnewbies/2012-June/005552.html
		http://www.spinics.net/lists/newbies/msg46709.html

		…
		The kernel sets up a small identity mapping (virtual == physical) as well as a the kernel direct mapping.

	System.map을 보면, __idmap_text_start ~ __idmap_text_end 사이의 심볼들을 볼 수 있다.
		그 중 __turn_mmu_on이 핵심이다.



	1. identity mapping이란?
		physical address == virtual address mapping
	2. 왜 __turn_mmu_on이 identity mapping으로 들어가야 하나? 이미 커널 공간에 대해 복사해 두고?
		커널 공간은 p <-> v 간 1:1 매핑이 아니다.
	3. identity mapping을 할 경우 기존 kernel mapping 된 영역이 덮여 쓰일 가능성이 있지 않나?
	  그렇다면 page table을 변경하기 전까지 실행되는 코드 주소가 override 되지 않을까?
		

	secondary_start_kernel
		cpu_switch_mm(mm->pgd, mm); 	// mm은 init_mm이고, page table을 switch 한다. (= cpu_v7_switch_mm)
			// TTB0의 레지스터를 설정한다.



	arm kernel 에서 task_struct, thread_info, switch_to 그리고 stack
	http://forum.falinux.com/zbxe/index.php?mid=lecture_tip&listStyle=list&page=10&document_srl=808363



2015.06.27


	kthread_bind


	update_process_times
		run_local_timers();
			raise_softirq(TIMER_SOFTIRQ);

	init_timers
		open_softirq(TIMER_SOFTIRQ, run_timer_softirq);
			struct tvec_base *base = __this_cpu_read(tvec_bases);
			if (time_after_eq(jiffies, base->timer_jiffies))



2015.07.04

	cascade(base, &base->tv2, INDEX(0))
	#define INDEX(N) ((base->timer_jiffies >> (TVR_BITS + (N) * TVN_BITS)) & TVN_MASK)			

		이해 안 가는 부분이 INDEX 부분인데, 현재 이 루틴이 하는 바를 이해하지 못해서이다.
		timer_jiffies의 값은 timer 루틴이 현재 알고 있는, 가장 가까운 만료 jiffies 값이다.
		이 값이 현재 jiffies 보다 작기 때문에 처리해야 할 timer를 찾는 과정을 수행하는 것이고, ..

		    Q. tvec은 array인데, timer_jiffies를 기준으로 하는 INDEX가 특정 array 중 하나가 아닌 or-ing을 나타내게 되지 않나?
		    Q. cascade에서 tvec에 timer가 있어서 옮겨 달고 나면 다음 tvec을 처리하지 않는데, 이렇게 되면 나머지 타이머들은 현재 timer_jiffies에 맞지 않는 자리에 위치한다.


	ida_init
	ida_pre_get
		ida_get_new



2015.07.11

	gcwq [percpu와 unbound_global_cwq]로 존재 (UNBOUND까지 별도의 cpu라 본다면 1:1 관계이다)
		pool [normal과 highpri]로 존재

	wq
		cwq ; cwq는 per-cpu wq로 cpu마다 존재한다.
			pool ; gcwq의 특정 pool을 가리키는데, 연결하는 조건이..?
		resquer ; gcwq와 독립적인 worker이며, 별도의 thread로 수행한다.

	qcwq


	cwq ; workqueue 생성시 만들어 준다.

	worker
		scheduled ; 처리해야 할 work의 리스트
		task ; 실행할 thread 구조체.



2015.07.25

	http://criticalblue.com/news/wp-content/uploads/2013/12/linux_scheduler.pdf


	cpu_stopper_thread
		migration/%d


	hrtimer_cpu_notify에서
		clockevents_notify를 호출한다.

	tick_init
		clockevents_register_notifier(&tick_notifier);

	clockevents_do_notify

	softirq
		.notifier_call = cpu_callback,

		.notifier_call = remote_softirq_cpu_notify,

	timer_cpu_notify


2015.08.01

	kthread_create_on_node <-> kthreadd가 전역 리스트에 등록된 create 요청을 처리하고 complete을 날리는 과정

	sched_class
	http://criticalblue.com/news/wp-content/uploads/2013/12/linux_scheduler.pdf

	stop	=> rt	=> fair	=> idle
	(percpu)                   (percpu)


	* copy_process 분석 필요.
	* cmwq 정리



	secondary_startup			// arch/arm/kernel/head.S
		secondary_start_kernel		// 


	arch/arm/mm/proc-v7-2level.S
		#define TTB_FLAGS_SMP   TTB_IRGN_WBWA|TTB_S|TTB_NOS|TTB_RGN_OC_WBWA
		#define PMD_FLAGS_SMP   PMD_SECT_WBWA|PMD_SECT_S

	CONFIG_CPU_HAS_ASID
	mcr p15, 0, r1, c13, c0, 1
	mcr p15, 0, r0, c2, c0, 0


	==========================================================================================

	* cpu_init() 함수에서 irq, abt, und mode로 전환하면서 stacks array를 각 모드의 sp로 저장한다.

	* vector_stub 어셈블리 매크로를 보면 어떤 모드에서 stub으로 진입 했든 항상 svc 모드로 전환하는 과정을 볼 수 있다.

	* 그렇다면 왜 항상 svc모드로 전환하는가?
		같은 질문이 stackoverflow에 올라와 있는데, 이렇게 처리했을 때의 장점은 두 가지다.

		(irq -> svc를 중심으로 한 설명이다)
		1. IRQ mode를 위한 별도의 stack이 필요하지 않다.
		2. SVC 모드로 전환함으로써 새로운 interrupt를 핸들링 할 수 있다.
		http://stackoverflow.com/questions/7915255/why-does-linux-arm-always-switch-to-supervisor-mode-during-exception-handling
		http://stackoverflow.com/questions/22928904/linux-kernel-arm-exception-stack-init

		[참고] arm exception
			http://www.ic.unicamp.br/~celio/mc404-2013/arm-manuals/ARM_exception_slides.pdf
		
	* 참고자료
		Interrupt handling in ARM
		http://venkateshabbarapu.blogspot.kr/2012/09/interrupt-handling-in-arm.html

		How ARM Supervisor Call Exception Handled in Linux
		http://pr1mary.blogspot.kr/2013/11/how-arm-supervisor-call-exception.html

		http://arm-linux-interview-questions.blogspot.kr/2013/04/arm-linux-abort-handler-implementation.html

	* arm linux kernel은 7개의 processor mode 중 어떤 모드에서 수행되나? (USR, IRQ, FIQ, SVC, ABT, UND, SYS ; sys가 os task를 위한 privileged mode이다)
		SVC mode 에서 수행된다.
		arm kernel 요구사항으로 svc 상태여야 한다는 내용.
		https://www.kernel.org/doc/Documentation/arm/Booting

		arm64에서는 별 말이 없다?
		https://www.kernel.org/doc/Documentation/arm64/booting.txt


	__stubs_start:
		vector_stub irq, IRQ_MODE, 4				// vector_irq 선언. correction 값은 익셉션 핸들링이 끝나고 어느 상태로 돌아가야 하나.
		.long	…
		.long   __irq_svc           @  3  (SVC_26 / SVC_32)

		vector_stub dabt, ABT_MODE, 8
		.long	…

		ector_stub pabt, ABT_MODE, 4
		.long	…
		
	__stubs_end:

		.equ    stubs_offset, __vectors_start + 0x200 - __stubs_start


	__vectors_start:
		…
		W(b)    vector_irq + stubs_offset
		…
	__vectors_end:



2015.08.08
	* cpu_switch_mm(mm->pgd, mm) 추후 분석


2015.08.15
	* root_domain
	* sched_domain

	sd_data 구성위치 : __sdt_alloc


2015.08.22
	scheduling시 load balancing을 위해 사용. tree형 계층 구조로 top을 제외하고 parent로 상위 cpu를 가리킴 (구현은 배열로)
	* sched_domain : 
	* sched_group : cpu별, 또는 여러 cpu를 묶어 구성한다. sched_domain 내의 하위구조로 존재하며, 내부의 sched_group은 환형 연결 리스트로 연결된다.


	CONFIG_TMPFS
	CONFIG_DEVTMPFS 가 정의되지 않아 devtmpfs_init.


	shmem_init

	* Shared Memory Virtual Filesystem
	https://www.kernel.org/doc/gorman/html/understand/understand015.html
		file이나 device에 해당하는 영역의 메모리 공유는 mmap() 함수로  MAP_SHARED라는 플래그를 주어 할 수 있다. 그러나 anonymous 영역에 대한 메모리 공유가 필요한 두 가지 케이스가 있다.
		mmap()에 MAP_SHARED가 주어졌지만 file backing이 아닐 경우와 shmget()으로 할당받고 shmat()으로 v.a.에 붙일 경우이다.



	[별도] CMA, GCMA
		http://gurugio.blogspot.kr/2014/05/cma-contiguous-memory-allocation.html
		https://lwn.net/Articles/480055/
		https://lwn.net/Articles/486301/
		https://events.linuxfoundation.org/images/stories/pdf/lceu2012_nazarwicz.pdf
		http://events.linuxfoundation.org/sites/events/files/slides/gcma-guaranteed_contiguous_memory_allocator-lfklf2014_0.pdf


2015.08.29

	uevent

	* Linux Device Driver Chapter 14.
		kobjects
			- Reference counting of objects
			- Sysfs representation
			- Data structure glue
			- Hotplug event handling : hardware의 연결/제거를 user space에 알리는 events 생성을 다룬다.

		kset
		ktype

	* struct class, struct bus_type, struct device, struct device_driver 선언 위치
		include/linux/device.h

	* struct subsys_private 선언위치
		drivers/base/base.h

	* struct subsys_private priv;
	  struct bus_type bus;

		버스 등록시 서로 연결된다.
		priv.bus = bus;
		bus.p = priv;






2015.09.05



	subsys_private	; bus_type과 class 구조체에 공통으로 포함된 자료구조로, 드라이버 core의 private 데이터(주로 관리용 자료구조)를 포함한다.
		struct kset subsys;

	driver_private

	klist_node ; klist ?


	struct device_private
		.device로 해당 struct device를 가리킨다.
	struct device


	kobject_uevent_env()

	bus_register(subsys)
		__bus_register에서 drivers_autoprobe = 1;


	subsys_system_register
		bus_register


	* klist iterate
		klist_iter_init_node(&klist, &klist_iter, …)
			; klist를 순회하기 위한 klist_iter를 채운다.
		while ((dev = next_device(&i)))
			; klist_iter로 순회한다.
			  next_device()는 klist_next로 iter를 이용한다.
			  struct klist_node *klist_next(struct klist_iter *i)
		klist_iter_exit(&i)


	device_release_driver

	topology_init
		register_cpu


	gic_init
		gic_init_bases
			alloc_irq_descs? 해서 irq_desc를 할당


	prepare_to_wait			<- wake_up() 깨워준다.
	schedule_timeout(timeout);
	finish_wait



2015.09.12

	initcall 분석 중...

	initcall level
		0 - early
		1 - core
		2 - postcore
		3 - arch
		4 - subsys
		5 - fs
		6 - device
		7 - late


	* namespace
		CONFIG_NAMESPACES

		namespace를 사용하는 경우 
		/proc/<PID>/ns 아래 UTS, IPC, PID, NET, MNT 파일들이 생성된다.

	* ptrace
		Process Tracer
		

	[Cortex-A series PG]	Table 11-3 Link Register Adjustments
	Exception		Adjustment		Return instruction		Instruction Returned to
	SVC			0			movs pc, r14			Next instruction
	Undef			0			movs pc, r14			Next instruction
	Prefetch Abort		-4			subs pc, r14, #4		Aborting instruction
	Data abort		-8			subs pc, r14, #8		Aborting instruction if precise
	FIQ			-4			subs pc, r14, #4		Next instruction
	IRQ			-4			subs pc, r14, #4		Next instruction


	* undefined instruction (UND exception)
		: 정의되지 않은 명령어가 execute level에서 실행
		  예를 들어 코프로세서 명령어가 실행되었지만, 해당 coprocessor가 없을 경우 undefined instruction exception 발생.
		

		__und_svc:
			svc_entry


		__und_svc_fault:

		__und_fault
			b do_undefinstr.
				call_undef_hook		// register_undef_hook로 등록된 hook에 지정된 함수를 호출한다.


	———————————————————————
	add r7, sp, #S_SP - 4   @ here for interlock avoidance
	mov r6, #-1         @  ""  ""      ""       ""
	add r2, sp, #(S_FRAME_SIZE + \stack_hole - 4)

	#define S_SP 52 /* offsetof(struct pt_regs, ARM_sp) @ */




	ldmia   sp, {r0 - pc}^          @ load r0 - pc, cpsr

	ARM condition codes
	————————+————————————————————————————————————————————————————————————————————————
	Suffix	|	Flags				Meaning
	————————+————————————————————————————————————————————————————————————————————————
	EQ	|	Z = 1				Equal
	NE	|	Z = 0				Not equal
	CS/HS	|	C = 1				Higher or same (unsigned >= )
	CC/LO	|	C = 0				Lower (unsigned < )
	MI	|	N = 1				Negative
	PL	|	N = 0				Positive or zero
	VS	|	V = 1				Overflow
	VC	|	V = 0				No overflow
	HI	|	C = 1, Z = 0			Higher (unsigned > )
	LS	|	C = 0 or Z = 1			Lower or same (unsigned <= )
	GE	|	N == V				Signed >=
	LT	|	N != V				Signed <
	GT	|	Z = 0, N == V			Signed >
	LE	|	Z = 1, N != V			Signed <=
	AL	|	Any				Always (usually omitted)
	————————+————————————————————————————————————————————————————————————————————————

	svc_entry
	…
	svc_exit



	head.S에서 가장 먼저 수행하는 코드
		: SVC 모드에서 수행한다.
		setmode PSR_F_BIT | PSR_I_BIT | SVC_MODE, r9 @ ensure svc mode and irqs disabled


	early_trap_init
		vector용으로 할당 받은 페이지에 복사
		0x0		: __vector_start ~ __vector_end		// vector table
		0x200 		: __stubs_start ~ __stubs_end		// stub macro
		0x1000-kuser_sz	: __kuser_helper_start ~ (0x1000-1)	// kuser_helper



2015.10.03
	nwfpe	

2015.10.10
	“sys/kernel”
	kernel_kobj = kobject_create_and_add("kernel", NULL);
	error = sysfs_create_group(kernel_kobj, &kernel_attr_group);


	kexec - kexec is a system call that implements the ability to shutdown your current kernel, and to start another kernel.
		It is like a reboot but it is independent of the system firmware.   And like a reboot you can start any kernel with it, not just Linux.

		“UEFI secure boot”을 kexec가 우회 했었는데, 3.17에서 signed된 kernel만 올릴 수 있도록 패치가 적용되었다.
		http://kernelnewbies.org/Linux_3.17
		http://lwn.net/Articles/603116/

		arm trust zone을 사용하는 secure os를 사용하기 위해 커널 3.18 이상을 사용...

		http://elinux.org/images/2/2f/ELC-2010-Damm-Kexec.pdf

	kexec/kdump : http://www.openseed.co.kr/1



	case SYSFS_KOBJ_BIN_ATTR:

	fs/sysfs/bin.c
	const struct file_operations bin_fops = {
		…
	};


	“notes”
	ELFNOTE 매크로로 지정해 주지 않았는데 왜 .notes 섹션이 보일까?
		http://kernelnewbies.org/vmlinux/asm-notes
		https://lwn.net/Articles/531148/


	fsnotify
	flock
	binfmt_XXX : binfmt_script (default), binfmt_elf, ..got

	mount_single
	debugfs같은 파일시스템은 하나의 instance를 공유한다. (test시 항상 참을 리턴)
	https://www.kernel.org/doc/Documentation/filesystems/vfs.txt


	dentry 할당의 의미는 무엇인가? (d_alloc)
	d_add


	random32_init 부터...


2015.10.17

	RCU_INIT_POINTER
	rcu_dereference_protected(p, c)
	// include/linux/rcupdate.h

2015.10.24
	lookup_dcache(name, dentry *dir, flags, *need_lookup)
		: d_lookup()을 하고, 찾으면 d_revalidate() 해서 리턴, 못 찾으면 d_alloc 해 리턴.
	lookup_real


	// d_lookup은 parent와 name 쌍을 사용한다.
	struct dentry *d_lookup(struct dentry *parent, struct qstr *name)
		d_lookup searches the children of the parent dentry for the name in question
		내부에서 __d_lookup 호출

	__d_lookup_rcu ; 왜 rcu 버전이 별도로 존재하는가?


	lru : superblock에 s_dentry_lru 리스트로 관리된다.


	hlist_bl_add_head_rcu 호출하는 함수: __d_rehash, d_obtain_alias



	struct net : include/net/net_namespace.h
	sturct net_generic : include/net/netns/generic.h


2015.10.31
	incude/net/sock.h
	struct sock - network layer representation of sockets
	struct proto - Networking protocol blocks we attach to sockets.


	include/linux/skbuff.h
	struct sk_buff

	include/linux/net.h
	struct socket
		struct file *file
		struct sock *sk
		struct proto_ops *ops


	netlink_create
	netlink_kernel_create


2015.11.07

	uevent_net_init
		netlink_kernel_create
			sock_create_lite
				sock_alloc


	struct dentry *mount_pseudo(struct file_system_type *, char *name, super_operations, dentry_operations, magic)
	 : sockfs는 sockfs_ops, sockfs_dentry_operations
		

	/proc/net/netlink
		group의 의미

	listeners의 의미
		http://softengcrunch.blogspot.kr/2010/12/communicating-with-kernel-via-netlink.html


	================================================================================

	bus_register(amba)

	struct bus_type
		struct subsys_private

	struct class
		struct subsys_private


2015.11.14
	driver model에서 struct bus_type의 역할은?

	* http://lxr.free-electrons.com/source/Documentation/driver-model/bus.txt

	
	subsys_system_register(bus_type을 등록한다) “/sys/bus/cpu”
	subsys_interface_register(&s3c2440_clk_interface);		// 버스가 이미 등록된 상태에서 bus->subsys_private->interface에 등록한다.

	device_create(struct class, …)


	/proc/<PID>/maps : vma 정보
	/proc/<PID>/pagemaps : pagetable

	https://www.kernel.org/doc/Documentation/filesystems/proc.txt
	https://www.kernel.org/doc/Documentation/vm/pagemap.txt


	platform device 등록시 지정한 resource의 ioports와 iomem 타입 정보는 /proc/ioports, /proc/iomem을 통해 확인할 수 있다.


2015.11.21
	device_init_wakeup


	fsr_info (이 테이블은 ARM ARM ‘Table B3-23 Short-descriptor format FSR encodings’ p.1406에 해당한다)
		do_DataAbort, do_PrefetchAbort에서 어떻게 사용되는가?

	hook_fault_code, hook_ifault_code를 사용해 fsr_info를 업데이트 한다.
		=> architecture version에 따라 달라질 경우
		=> hw_breakpoint 사용시 trap 처리가 필요할 경우


	.macro define_processor_functions name:req, dabort:req, pabort:req, …

	define_processor_functions v7, dabort=v7_early_abort, pabort=v7_pabort, …

		=> dabort는 어떻게 사용되지? processor_functions를 kernel에서 가리키는 구조체가 있을텐데?
			arch/arm/include/asm/proc-fns.h 의 struct process 내에 _data_abort가 있음

			arch/arm/include/asm/procinfo.h 의 struct proc_info_list 내에 struct process가 있음

	arch/arm/include/asm/glue-df.h : Data Abort Model
		v7_early  - ARMv7 generic early abort handler

		define CPU_DABORT_HANDLER v7_early_abort
		// 	arch/arm/mm/abort-ev7.S 사용 (MULTI_DABORT가 아니다)

	arch/arm/include/asm/glue-pf.h : Prefetch Abort Model
		v7        - ARMv7: IFSR and IFAR


	arch/arm/kernel/entry-armv.S
		.macro dabrt_helper

	__dabt_svc:
		svc_entry
		..
		dabt_helper	-> CPU_DABORT_HANDLER // v7_early_abort -> do_DataAbort




	/sys/bus/amba/drivers/mmci-pl18x # ls
	bind
	mb:mmci -> ../../../../devices/mb:mmci
	uevent
	unbind

	/sys/bus/amba/drivers/mmci-pl18x # unbind “mb:mmci” > unbind
	/sys/bus/amba/drivers/mmci-pl18x # ls
	bind
	uevent
	unbind
	
	/sys/bus/amba/drivers/mmci-pl18x # unbind “mb:mmci” > bind
	mmci-pl18x mb:mmci: mmc0: PL181 manf 41 rev0 at 0x10005000 irq 41,r2 (pio)
	/sys/bus/amba/drivers/mmci-pl18x # ls
	bind
	mb:mmci -> ../../../../devices/mb:mmci
	uevent
	unbind



	uevent…
	kobject_uevent
		kobject_uevent_env


2015.11.28

	alignment_init
	clocksource_done_booting

	anon_inode_init
	populate_rootfs

	sched_clock_syscore_init
	timer_init_syscore_ops
	proc_execdomains_init
	ioresource_init
	uid_cache_init
	


	/proc/kallsysms have symbols of dynamically loaded modules as well static code and system.map is symbol tables of only static code.


	MODULE_VERSION(..) 사용한 모듈들
		xz_dev, libata, smsc911x,tcp_cubic, 


	stop_sched_class
		cpu_stopper_thread



	http://criticalblue.com/news/wp-content/uploads/2013/12/linux_scheduler.pdf

	#define for_each_class(class) \
		for (class = sched_class_highest; class; class = class->next)


	struct sched_class
	struct sched_entity


2015.12.12

	timekeeping_init
	clocksource_change (v2m_timer1) 로그 출력
	rtc 드라이버 초기화

	부팅 후 timerkeeper의 값을 display 해보니 1449xxxxxx.
	연도로 계산하면 45년.
	UTC 1970 + 45 => 2015



	stop_machine -> stop_cpus



2015.12.19
	/proc/<PID>/fd

	eventfd 예제
	3 -> anon_inode:[eventfd]

	unlink 삭제 예제
	삭제전: /home/freestyle/kernel/iamroot9C/debug_with_qemu/test_code/anon_inode/file
	삭제후: /home/freestyle/kernel/iamroot9C/debug_with_qemu/test_code/anon_inode/file (deleted)



2015.12.26

	1. argument를 전달하는 부분
	2. argument pool에 파싱 함수를 등록하는 부분


	parse_args(“early options”, …, do_early_param)
	parse_args(“Booting kernel”, …, unknown_bootoption)
		parse_one 호출
			- early_init


	lds 매크로 RO_DATA_SECTION에 의해 거의 마지막에 아래와 같이 배치
		__start__param
		*(__param)	<- __level_param_cb() / core_param(), module_param() -> 결국 __module_param_call
		__end__param

	lds 매크로 INIT_SETUP에 의해 아래와 같이 배치.
		__setup_start
		*(.init.setup)	<- 여기에 등록해주는 매크로는 __setup()
		__setup_end

	__setup 등록





	initrd
		=> initial ram disk. bootloader가 메모리에 필요한 파일을 올리고 커널에게 제어를 넘긴다. 커널은 real root filesystem으로 교체해 작업한다.
		gzipped filesystem image. ext2 같은 파일포맷으로 생성.
	initramfs => cpio

	rootfs

	CONFIG_BLK_DEV_INITRD=y
	CONFIG_INITRAMFS_SOURCE=""
		=> initramfs 사용시

	CONFIG_BLK_DEV_RAM
		=> block device : ext2 등으로 꾸며진 rootfs를 mount하기 위한 설정.


	android
		CMDLINE root=/dev/ram init=/init
		rootfs.img
		/system
		/data
		/cache


	식사 후 ramfs 분석
	https://www.kernel.org/doc/Documentation/filesystems/ramfs-rootfs-initramfs.txt

	“ramfs”
		Ramfs는 매우 간단한 파일시스템으로, 리눅스의 디스크 캐시 매커니즘(page cache와 dentry cache)을 export 한다.
		동적으로 재조정 가능한 ram-based 파일시스템이다.

		ramfs로 사용된 페이지들은 backing device에 쓰이지 못하기 때문에 clean되지 않는다.

		=> 리눅스에서 다음과 같이 mount 해 사용 가능하다. 주어진 size 이상으로 data를 계속 쓸 수 있다.
		mount -t ramfs -o size=5m tmpfs /mnt/ram1

		=> 다음과 같이 mount 하였을 경우, block device operation이 호출될까???
		mount -t ramfs /dev/ram0 /mnt/ram2

	“ram disk”
		보다 오래된 ram disk 메커니즘은 RAM 외에 공간에 파일시스템을 위한 의미론적 block device를 만들고 backing store로 사용한다.
		block device는 고정된 크기이므로 그곳에 마운트된 파일시스템도 고정된 크기다.
		fack block device와 page cache 사이에 불필요한 메모리 복사가 일어난다. 여기에 dentry까지 생성하고 삭제된다.
		ext2 같이 이를 포맷하고 데이터를 처리할 파일시스템도 필요하다.

		ramdisk는 보다 유연하고 편리한 인터페이스를 제공하는 loopback device의 등장으로 구식이 되었다.
		loopback device는 메모리 덩어리가 아니라 파일에 의미론적 블럭 디바이스를 생성한다.

	“tmpfs”
		ramfs는 모든 메모리를 다 쓸 때까지 계속해서 쓸 수 있고, VM은 ramfs가 backing store를 갖지 못하므로 free시키지 못한다.
		root나 권한이 부여된 user만이 ramfs mount에 write access가 허용된다.

		ramfs에서 파생된 tmpfs는 size제한을 둘 수 있고, swap space에 data를 쓸 수 있다. 따라서 일반 user도 사용 가능하다.
		See Documentation/filesystems/tmpfs.txt.

	“rootfs”
		ramfs의 특별한 인스턴스이다(tmpfs가 선택되었다면 tmpfs). init process를 죽이지 못하는 것과 같은 이유로 rootfs를 언마운트를 할 수 없다.
		kernel은 empty list를 처리하는대신 empty list가 될 수 없도록 처리했다.

		대개 시스템은 rootfs 위로 다른 파일시스템을 마운트하고 rootfs를 무시한다.

	“initramfs”
		2.6버전부터 gziped “cpio” format archive를 포함되는데, 부팅하며 rootfs에 풀린다.
		압축 해제 후, rootfs 내에서 init을 찾아 PID 1로 실행시킬 수 있는지 검사하는데, 가능하다면 init으로 real root device를 위치시키고 마운트 시킨다.
		init을 찾지 못하면 이전 코드부분에서 root partition을 배치시키고 마운트 시켜 /sbin/init의 변종을 실행한다.


2016.01.02
	unpack_to_rootfs 분석 계속. 잊고 있던 rootfs mount 하는 코드 찾아감.
	
	https://www.kernel.org/doc/Documentation/early-userspace/buffer-format.txt
	https://www.kernel.org/doc/Documentation/blockdev/ramdisk.txt

	scripts/gen_initramfs_list.sh


2016.01.09
	device_initcall(6) 시작.
		syscore로 등록되는 것들 : sched_clock, timer_init, 


	struct task_struct -> struct cred -> struct user_struct

	/sys/kernel/slab : 전체 slab 정보. merge된 것들은 alias로 보여준다.
	/proc/slabinfo : merge되고 실제 존재하는 slab cache 목록만 보여준다.


	__copy_to_user, __copy_from_user 분석 해보자…


2016.01.16
	timer_create	: timer
	clock_gettime	: clock

	gettimeofday : CLOCK_REALTIME과 같은 특성. deprecated.

	process_cpu_timer_create : break point를 걸어도 호출되지 않았음.



	suspend_devices_and_enter
		dpm_suspend_start



	tick_suspend
		struct tick_device *td = &__get_cpu_var(tick_cpu_device);

		struct tick_device {
			struct clock_event_device *evtdev;	// tick_setup_device에서 설정
			enum tick_device_mode mode;
		};


	percpu_timer_setup
		struct clock_event_device *evt = &per_cpu(percpu_clockevent, cpu);


	

	qemu 실행순서 trace
	1. schedule_preempt_disabled()
	2. __schedule()
	3. __schedule()
	4. __schedule()
	5. kthreadd
	6. kernel_init



	==============================================================================================================================
	- twd_handler 등록과정
		MACHINE VEXPRESS
			.init_irq = v2m_init_irq
				ct_desc->init_irq() => ct_ca9x4_init_irq => gic_init, ca9x4_twd_init => twd_local_timer_register => twd_local_timer_common_register
					request_percpu_irq(twd_ppi, twd_handler, “twd”, twd_evt)

	- twd_handler 호출순서
		gic_handle_irq
			handle_IRQ
				generic_handle_irq
					generic_handle_irq_desc
						handle_percpu_devid_irq (irq=29) ; PPI
							twd_handler

	- twd_handler 동작
		if twd_timer_ack()
			evt->event_handler(evt);	// evt는 clock_event_device

	- event_handler의 등록 위치
		tick_set_periodic_handler		// periodic한 clock event (tick과 같은)에 대한 이벤트 핸들러 지정.
			if (!broadcast)
				dev->event_handler = tick_handle_periodic;	// core마다 호출된다.
			else
				dev->event_handler = tick_handle_periodic_broadcast;

	- tick_handle_periodic
		tick_periodic(cpu);
			if (tick_do_timer_cpu == cpu) {
				tick_next_period = ktime_add(tick_next_period, tick_period);
				do_timer(1);
					jiffies_64 += ticks;
					update_wall_time();
					calc_global_load(ticks);
			update_process_times(user_mode(get_irq_regs()));
			profile_tick(CPU_PROFILING);


	Q. scheduler는 각 cpu마다 수행되나?
		__schedule은 그냥 함수. 호출 가능한 시점이 되면 어느 core에서든 호출된다. runqueue에 등록된 task 중 하나를 선택해 호출한다.
	Q. scheduler_tick이란?
	Q. tick은 각 core마다 발생하나?
	==============================================================================================================================

	* request_percpu_irq와 enable_percpu_irq 분석할 것

		twd_timer_setup			// twd_local_timer_common_register에서 request_percpu_irq로 twd 등록 후 local_timer_register에서부터 호출.
			clockevents_config_and_register(clk, twd_timer_rate, 0xf, 0xffffffff); //clock_event_device를 설정하고 등록한다.
			enable_percpu_irq(clk->irq, 0)

	==============================================================================================================================

	인터럽트(irq) 호출 순서

	__irq_svc		// setup_arch에서 handle_arch_irq에 machine의 handle_irq를 저장해 두었다.
		=handle_arch_irq 로 pc이동

	MACHINE VEXPRESS
		.handle_irq = gic_handle_irq
			handle_IRQ

	handle_IRQ(irq, regs)
		old_regs = set_irq_regs(regs)
		irq_enter()				// add_preempt_count(HARDIRQ_OFFSET)
		generic_handle_irq(irq)
		irq_exit()				// 
		set_irq_regs(old_regs)

	generic_handle_irq
		generic_handle_irq_desc(irq, desc)
			irq_desc desc = irq_to_desc(irq)
			generic_handle_irq_desc(irq, desc)
				desc->handle_irq(irq, desc)





2016.01.23

shift + v 로 주석 시킬 라인은 선택 한 후에.. 
-> ( 이거 그대로 입력 하면 됨 )            :norm i//
콜론 + norm + i + / + / 
콜론은 확장 입력모드로 .. norm 은 normal의 약어 ( 일반 모드에서 키 입력 상태로 비슷하게 만듬 )
i < insert  ?? 무엇을 ??  / / <-- 요거 2개를 그럼
// 주석 완성
해제 : 주석이 있는 맨 앞부분에 커서를 위치하고 
위와 마찬가지로 
:norm xx               ( x는 한글자 지우기. )



http://briancarper.net/blog/165.html



2016.01.30
	ps axjf <- parent process까지 출력.
	pstree  <- kthread는 안 보인다.


	static int __init init_workqueues(void)
	early_initcall(init_workqueues);
		create_worker
			kthread_create_on_node
			kthread_create

	schedule_work
		queue_work
			queue_work_on



2016.02.06
	kernel_init
		init_post
			run_init_process	






2016.02.13
	busybox: ps -o pid,ppid,comm
		parrent 보기


2016.02.20
	* need_resched 플래그 설정하는 부분(resched_task())
		- scheduler_tick()에서 프로세스가 타임슬라이스를 모두 소비한 경우

		- try_to_wake_up()에서 현재 프로세스보다 높은 우선 순위를 가진 프로세스가 깨어난 경우
			check_preempt_curr()


	* TIF에 NEED_RESCHED를 기록하는 부분
	tick_handle_periodic
		tick_periodic		// periodic tick인 경우
			update_process_times
				scheduler_tick
					curr->sched_class->task_tick()



	.task_tick = task_tick_fair;	// scheduler tick hitting a task of our scheduling class:

	for_each_sched_entity(se)
		entity_tick

			check_preempt_tick	// fair.c: Preempt the current task with a newly woken task if needed:
				resched_task	// TIF에 need_resched set.



	* resched_task를 호출하는 다른 예

	ttwu_do_wakeup
		check_preempt_curr()



	* TIF에서 NEED_RESCHED를 검사해 호출하는 부분
		__irq_svc
			svc_entry
			irq_handler
			TIF check 후 svc_preempt
				preempt_schedule_irq
					local_irq_enable
					__schedule
					local_irq_disable
			svc_exit


		ret_to_user
			_TIF_WORK_MASK(
			work_pending
	


	* timer에 의한 동작
		run_local_timers
			raise_softirq(TIMER_SOFTIRQ)
				raise_softirq_irqoff
					wakeup_softirqd
						wake_up_process
							try_to_wake_up
		
			

	__switch_to에서 마지막에 pc 바뀌면 이후의 코드가 수행이 안 되는 게 아닌가?



2016.02.27



2016.03.05
	vector_stub : irq, dabt, pabt, und
	vector_swi
		sys_call_table / sys_oabi_call_table
		arm_syscall	; 특별한 syscall들

	sys_syscall
		sys_fork_wrapper
		sys_clone_wrapper


	sys_fork_wrapper
		add r0, sp, #S_OFF	@ r4/r5 register


	(function call이 아니라 exception으로 r4, r5를 레지스터로 전달)

	do_fork…



2016.03.12
	rtmutex

2016.03.19

2016.03.26

2016.04.02

task_struct.prio:
    0-99 -> Realtime
    100-140 -> Normal priority

ps/stat "prio" field:
    task_struct.prio - MAX_RT_PRIO (100)
    (-100)-(-1) -> Realtime
    0-40 -> Normal Priority

stat "rt_priority" field:
    0 -> normal
    1-99 -> realtime

stat "policy" field:
    0 -> SCHED_OTHER (normal)
    1 -> SCHED_FIFO
    2 -> SCHED_RR (realtime)
	


2016.04.16

	switch_new_context
		__new_context
		cpu_switch_mm



	http://www.2cto.com/os/201411/349997.html
	https://lwn.net/Articles/383162/
	http://barriosstory.blogspot.kr/2010/02/improve-scalability-of-rmap-scanning-of.html

	anon_vma_chain_link



2016.04.23


	__do_page_fault
		vma = find_vma(mm, addr)
		handle_mm_fault(mm, vma, …)
			handle_pte_fault
				do_swap_page
				do_wp_page


2016.04.30

	* vm_file
		

	* struct address_space의 역할?

	페이지 캐시 : 디스크에 접근시 시간이 오래 걸리므로 읽은 데이터를 물리적 페이지에 저장하는 기법.
		- 디스크에 접근한 데이터만 페이지 캐시로 생성되나?
	한 번 접근한 데이터를 다시 접근하면 이 페이지 캐시를 뒤져 page를 리턴하는데, 물리적 블럭이 캐시된 페이지를 찾을 때 address_mapping이라는 구조체를 참조하게 된다.

	페이지가 페이지 캐시로 사용될 때, address_space를 mapping이라는 포인터로 가리킨다.

	task_struct->file->f_dentry->d_inode->i_mapping
		
		find_get_page(mapping, index);		


	pgoff_t index; /* Our offset within mapping. */


	vfs에서 file을 읽어올 경우
	1) page cache를 안 쓸 경우
	2) page cache를 쓸 경우


	* address_space_operations
		각 fs마다 구현해 놓는다.


	address_space는 page cache를 구현하는, 아주 중요한 역할을 하는 구조체이다.
	또한 실제로 파일시스템에서 블록을 읽기 위한 기능을 구현하는 address_space_operations 구조체를 포함하기도 한다. 

	file_operations 구조체는 응용 프로그래머들이 일반적으로 사용하는 open, read, write, close, ioctl, mmap 등과 연관되는 함수이다.
	일반적으로 file_operations의 함수들은 최종적으로 address_space_operations의 함수들을 호출해 실제적으로 block device에서 페이지들을 읽게 된다.




	inode <-> address_space 1:1 매핑

	- page cache 는 struct address_space 구조체로 관리됩니다.
	- 보통 inode에 들어 있는데요, i_mapping 변수 입니다.
	- struct address_space 구조체의 page_tree 를 따라가시면 현재 page cache 에서 캐쉬하고 있는 각 page 를 알수 있습니다. (따라가는 부분은 linux 소스 코드를 확인해 보세요)
	- 즉, struct page 구조체 정보를 알수 있는데요, struct page 구조체 정보에서 실제 물리주소 정보를 알아내실수 있을듯 합니다.





	raw_spin_is_contended 에 대한 주석 달기



2016.05.14

	향후 진행 방향
		- copy_process 분석 후 리눅스 커널의 이해를 기준으로 소스 분석
		- aarch64 학습
	책


2016.05.21
	휴식

2016.05.28
		- aarch64 chapter 3까지 리딩

	
	check_and_switch_context
		if (!((mm->context.id ^ cpu_last_asid) >> ASID_BITS))
		else if (irqs_disabled())
		else
			switch_new_context(mm);		
				__new_context(mm);
					…
					flush_context();
					smp_call_function(reset_context, NULL, 1);
				cpu_switch_mm(mm->pgd, mm);


	contextidr p.1532

	config PID_IN_CONTEXTIDR 설정된 경우에만. (vexpress는 설정 안 되어 있음)
		Say Y here only if you are planning to use hardware trace tools with this kernel.

	contextidr_notifier
		asm volatile(
		"   mrc p15, 0, %0, c13, c0, 1\n"	// read contextidr
		"   bfi %1, %0, #0, %2\n"
		"   mcr p15, 0, %1, c13, c0, 1\n"
		: "=r" (contextidr), "+r" (pid)
		: "I" (ASID_BITS));







	mmap, vm_area_struct

	https://www.kernel.org/pub/linux/kernel/people/mochel/doc/papers/ols-2005/mochel.pdf

	http://hoonycream.tistory.com/entry/udev
	http://iamhjoo.tistory.com/17
	https://www.google.co.kr/search?q=uevent&biw=1276&bih=705&tbm=isch&imgil=bk36wyBJFm-jqM%253A%253BedAaDp9ntgpLsM%253Bhttp%25253A%25252F%25252Fshunzi610747304.blog.163.com%25252Fblog%25252Fstatic%25252F509997342011101441223936%25252F&source=iu&pf=m&fir=bk36wyBJFm-jqM%253A%252CedAaDp9ntgpLsM%252C_&usg=__SjFnjwDdQuKIGTJbNBsO-gLXiaA%3D#imgrc=bk36wyBJFm-jqM%3A&usg=__SjFnjwDdQuKIGTJbNBsO-gLXiaA%3D
	https://www.kernel.org/doc/pending/hotplug.txt
	http://com.odroid.com/sigong/nf_board/nboard_view.php?brd_id=odroidseven&bid=415
	http://stackoverflow.com/questions/22803469/uevent-sent-from-kernel-to-user-space-udev
	http://blog.daum.net/baramjin/16011051
	https://www.google.co.kr/?gws_rd=ssl#q=sysfs+attribute+groups
	http://kroah.com/log/blog/2013/06/26/how-to-create-a-sysfs-file-correctly/

	zlam, zcache?


===================================================================
공부할 것
===================================================================

	절반은 aarch64 분석 / 절반은 커널 소스 분석


	1) AArch64 분석
		: ARMv8 Architecture PG (296 pages)   에상(5~6장)
			용도가 다양하다.
			- kernel
			- llvm backend
			- hypervisor

	2) 커널 소스분석
		: 현재 분석 중인 코드
			do_fork는 분석 완료. 추가로 볼 function에 대한 것 추가로 몇 가지.

		: OS 책
			understanding linux kernel 3판 (2.6) 학습 & 현재 커널에서 코드로 확인 (20주)

		: embedded os 전체를 볼 수 있으며 / 분석하기 편한 작은 코드량 (전원찬님)
		  aarch64, 많은 Document, 많은 개발자가 붙어 있는 os (나)

		  secure os - Trusty TEE(추후 공개 예정, os?), tlk, OP-TEE/optee-os, OPEN-TEE
		  micro kernel - freeRTOS, uCOS
                 hypervisor(kvm) -
		  IoT os - 
		  automotive os - 

		: new version linux
			시간이 많이 필요함. 새로 보는 수준일 것

	* 볼 것
		do_fork
			copy_process
				copy_mm
					dup_mm
						dup_mmap
							copy_page_range
								copy_pud_range
									copy_pmd_range
										copy_pte_range

		전원찬님
		* TEE OS 같은 소스 분석
		* aarch64 보는 방식, 범위
			memory 관리?


		do_execve
		user mode에서 kernel로 전환하는 과정 <-> ret_to_user

		scheduler
		context_switch

		initcall 나머지 부분들

		vma 관리

		smp에서 다른 core들이 idle 상태에서 언제 스케쥴링 되어 태스크를 실행하는지


	* cpuset
	* cgroup

	* RCU

	* page fault
	* interrupt handling

	* scheduling
		sched_class / sched_domain, sched_group

	* context switching

	* vm_area_struct
		.vm_ops




===================================================================
SIDE MENU
===================================================================

o Compiler

	[llvm]
		http://www.slideshare.net/Hybrid0/llvm-28276305
		http://www.aosabook.org/en/llvm.html
		http://en.wikipedia.org/wiki/LLVM
		http://clang.llvm.org/
		http://llvm.linuxfoundation.org/index.php/Main_Page

	[gcc]

		http://gcc.gnu.org/onlinedocs/gccint
		http://gcc.gnu.org/onlinedocs/gcc/Debugging-Options.html

	GCC Intermediate Representations (1) - GENERIC (tree)
		http://studyfoss.egloos.com/5117056
	GCC Intermediate Representations (2) - GIMPLE
		http://studyfoss.egloos.com/5167039

	spec 파일 이용하기
		http://studyfoss.egloos.com/5037962
	gcc 실행 과정
		http://studyfoss.egloos.com/5273402
	컴파일러 실행 과정
		http://studyfoss.egloos.com/5274269
	컴파일 최적화 과정 - 개요
		http://studyfoss.egloos.com/5276500

o c++
	LLVM C++ 코딩 가이드라인 살펴보기
		http://minjang.egloos.com/2794928












ACCESS_ONCE()
cpu_relax()
__asm__ __volatile__


===================================================================
INITCALL
===================================================================

arch_initcall(customize_machine);
	machine_desc->init_machine();	// .init_machine   = v2m_init,
		v2m_init		// .init_tile  = ct_ca9x4_init,
			ct_ca9x4_init	// l2x0_init
				outer_cache.inv_range = l2x0_inv_range;

include/linux/init.h

	__define_initcall()을 재정의. 호출 순서와 section이 지정
	initcall_debug를 enable 해서 살펴볼 것.


	kernel_init
		do_basic_setup
			do_initcalls // loop을 돌면서 등록한 함수들 순차적으로 실행
				do_initcall_level



valgrind/duma
ftrace

aarch64
https://gcc.gnu.org/onlinedocs/gcc/AArch64-Options.html

iometer - gdb, strace를 사용하자.

kthreadd (2)
	ksoftirqd (13)	// /proc/13/status를 열어보니 PPid가 2.

pstree -lnps

init -> systemd

strace : system call trace
ltrace : library call trace


복귀주소에 대한 설명.
exception 발생시점이 언제인가, 종류에 따라 어디로 이동해야 하나.
http://forum.falinux.com/zbxe/?mid=lecture_tip&sort_index=regdate&order_type=desc&document_srl=552369


Cortex-A series Programming Guide 중에서

The steps taken to handle an interrupt are as follows:
1. An IRQ exception is raised by external hardware. The processor performs several steps automatically.
  The contents of the PC in the current execution mode are stored in LR_IRQ. The CPSR register is copied to SPSR_IRQ.
  The bottom byte of the CPSR is updated to change to IRQ mode, and to disable IRQ which prevent further exceptions from occurring.
  The PC is set to IRQ entry in the vector table.
  현재 실행 모드의 PC가 LR_IRQ(banked register)에 저장되고, CPSR은 SPSR_IRQ에 복사된다.
  CPSR의 하위바이트(5비트짜리 실행 모드)가 IRQ 모드로 변경되고, 추가적인 code가 실행되어 IRQ를 막는다.
  벡터 테이블의 IRQ entry로 PC가 변경된다.

2. The instruction at the IRQ entry in the vector table (a branch to the interrupt handler) is executed.
  벡터 테이블의 IRQ entry의 명령이 실행된다 (인터럽트 핸들러로 점프)

3. The interrupt handler saves the context of the interrupted program (that is, it pushes onto the stack any registers which will be corrupted by the handler).
  인터럽트 핸들러는 인터럽트된 프로그램의 context를 저장한다 (핸들러에 의해 변경되는 레지스터들이 스택에 저장된다)

4. The interrupt handler determines which interrupt source needs to be processed and calls the appropriate device driver.
  인터럽트 핸들러는 어떤 인터럽트 소스가 처리되어야 하는지 결정하고, 적합한 디바이스 드라이버를 호출한다.

5. Finally, the SPSR_IRQ is copied back into the CPSR, which switches the system back to the previous execution mode. At the same time, the PC is restored from the LR_IRQ.
  마지막으로, SPSR_IRQ가 CPSR로 복원되고, 이전 실행 모드로 돌아간다. 동시에 PC는 LR_IRQ로부터 복원된다.



__irq_svc:
	svc_entry
	irq_handler

	svn_preempt

	svc_exit




	.macro
UNWIND(.fnstart)
UNWIND(.save {r0 - pc})	<-> stmfd sp!, {r0 - pc}
UNWIND(.fnend)

http://www.univ-orleans.fr/SCIENCES/INFO/RESSOURCES/webada/doc/gnat/as_9.html
http://sourceware.org/ml/libc-ports/2013-04/msg00094.html



Stack type	        Push	        Pop
Full  descending	STMFD (STMDB)	LDMFD (LDMIA)	; push시 감소부터 하고 저장, pop시 증가부터 하고 로드.
Full  ascending	        STMFA (STMIB)	LDMFA (LDMDA)
Empty descending	STMED (STMDA)	LDMED (LDMIB)
Empty ascending	        STMEA (STMIA)	LDMEA (LDMDB)

http://infocenter.arm.com/help/index.jsp?topic=/com.arm.doc.dui0068b/Cacbgchh.html
http://www.davespace.co.uk/arm/introduction-to-arm/stack.html

Moving interrupts to threads
http://lwn.net/Articles/302043/








===================================================================
	CCI-400
===================================================================

* Additional reading

This section lists publications by ARM and by third parties.
See Infocenter, http://infocenter.arm.com, for access to ARM documentation.
See onARM, http://www.onarm.com, for embedded software development resources including
the Cortex Microcontroller Software Interface Standard (CMSIS).

- ARM publications
	• AMBA® AXI™ and ACE™ Protocol Specification, AXI3™, AXI4™, AXI4-Lite™, ACE and
ACE-Lite™ (ARM IHI 0022).

	• CoreLink CCI-400 Cache Coherent Interconnect Integration Manual (ARM DII 0264).
	• CoreLink CCI-400 Cache Coherent Interconnect Implementation Guide
(ARM DII 0263).
	• CoreLink QVN Protocol Specification (ARM IHI 0063).




===================================================================
	Cache
===================================================================

	* http://www.cse.unsw.edu.au/~cs9242/08/lectures/04-cachex6.pdf
	* http://en.wikipedia.org/wiki/CPU_cache
	* What every programmer should know about memory, Part 1
		http://lwn.net/Articles/250967/
		http://lwn.net/Articles/252125/
		http://lwn.net/Articles/253361/







===================================================================
	raspberry pi
===================================================================

	- kernel을 local build할 수 있다고 하는데, 무슨 말이지?








NO-HZ.txt 정리

scheduling-clock interrupts를 매니징 하는 3가지 주요 방법
  (scheduling-clock ticks 또는 간단히 ticks)

1. scheduling-clock ticks를 생략하지 않는 방법 (CONFIG_HZ_PERIODIC=y or CONFIG_NO_HZ=n)
2. scheduling-clock ticks를 idle CPUs에서 생략하는 방법 (CONFIG_NO_HZ_IDLE=y or CONFIG_NO_HZ=y)
3. scheduling-clock ticks를 idle 상태이거나 하나의 runnable task만 있을 때 생략하는 방법 (CONFIG_NO_HZ_FULL=y)

3번은 HPC 종류의 workloads이거나 realtime applications에서만 쓰이고, 보통 2번을 선택.













tmux

#! /bin/sh
# Yubin totally wrote this one herself
# Run this script outside of tmux!
for name in `tmux ls -F '#{session_name}'`; do
  tmux setenv -g -t $name DISPLAY $DISPLAY #set display for all sessions
done




tmux setenv -g -t DISPLAY $DISPLAY












https://www.linux.co.kr/home2/board/bbs/board.php?bo_table=lecture&wr_id=1642&sca=1&sca2=32

Concurrency Problem
  * interrupt
  * preemptive
  * smp
  * delayed function

Kernel locking
  * semaphore
  * mutex


- semaphore (커널 버전에 따라 달라졌다)
  include/linux/semaphore.h
  kernel/semaphore.c

  * DEFINE_SEMAPHORE(name) … 정적 초기화
  * sema_init(&sem, init_val) … 동적 초기화
  * down_interruptible(), down_killable(), up()
    down_interruptible()을 보면
      raw_spin_lock_irqsave()
       if (sem->count > 0)    // 0보다 크면 진입
         sem->count--;
       else
         __down_interruptible();
      raw_spin_unlock_irqrestore()











$ tree arch/arm/
arch/arm/
|-- Kconfig
|-- Kconfig-nommu
|-- Kconfig.debug
|-- Makefile
|-- boot
|-- common
|-- configs
|-- crypto
|-- firmware
|-- include
|-- kernel
|-- kvm
|-- lib
…
|-- mach-vexpress
…
|-- mm
|-- net
|-- nwfpe
|-- oprofile
|-- plat-iop
|-- plat-omap
|-- plat-orion
|-- plat-pxa
|-- plat-samsung
|-- plat-versatile
|-- probes
|-- tools
|-- vdso
|-- vfp
`-- xen

$ tree arch/arm/boot
arch/arm/boot
|-- Image
|-- Makefile
|-- bootp
|   |-- Makefile
|   |-- bootp.lds
|   |-- init.S
|   |-- initrd.S
|   `-- kernel.S
|-- compressed
|   |-- Makefile
|   |-- ashldi3.S
|   |-- atags_to_fdt.c
|   |-- big-endian.S
|   |-- bswapsdi2.S
|   |-- debug.S
|   |-- decompress.c
|   |-- efi-header.S
|   |-- head-sa1100.S
|   |-- head-sharpsl.S
|   |-- head-xscale.S
|   |-- head.S			// compressed/head.S
|   |-- hyp-stub.S
|   |-- lib1funcs.S
|   |-- libfdt_env.h
|   |-- ll_char_wr.S
|   |-- misc.c
|   |-- piggy.S
|   |-- piggy.gzip
|   |-- string.c
|   |-- vmlinux
|   |-- vmlinux.lds
|   `-- vmlinux.lds.S
|-- dts
|-- install.sh
`-- zImage

arch/arm/kernel
|-- Makefile
|-- arch_timer.c
|-- armksyms.c
|-- asm-offsets.c
|-- atags.h
|-- atags_compat.c
|-- atags_parse.c
|-- atags_proc.c
|-- bios32.c
|-- calls.S
|-- cpuidle.c
|-- crash_dump.c
|-- debug.S
|-- devtree.c
|-- dma-isa.c
|-- dma.c
|-- early_printk.c
|-- efi.c
|-- elf.c
|-- entry-armv.S
|-- entry-common.S
|-- entry-ftrace.S
|-- entry-header.S
|-- entry-v7m.S
|-- fiq.c
|-- fiqasm.S
|-- ftrace.c
|-- head-common.S
|-- head-nommu.S
|-- head.S			// kernel/head.S
|-- hibernate.c
|-- hw_breakpoint.c
|-- hyp-stub.S
|-- insn.c
|-- io.c
|-- irq.c
|-- isa.c
|-- iwmmxt.S
|-- jump_label.c
|-- kgdb.c
|-- machine_kexec.c
|-- module-plts.c
|-- module.c
|-- module.lds
|-- opcodes.c
|-- paravirt.c
|-- patch.c
|-- perf_callchain.c
|-- perf_event_v6.c
|-- perf_event_v7.c
|-- perf_event_xscale.c
|-- perf_regs.c
|-- pj4-cp0.c
|-- process.c
|-- psci_smp.c
|-- ptrace.c
|-- reboot.c
|-- reboot.h
|-- relocate_kernel.S
|-- return_address.c
|-- setup.c
|-- signal.c
|-- sigreturn_codes.S
|-- sleep.S
|-- smccc-call.S
|-- smp.c
|-- smp_scu.c
|-- smp_tlb.c
|-- smp_twd.c
|-- stacktrace.c
|-- suspend.c
|-- swp_emulate.c
|-- sys_arm.c
|-- sys_oabi-compat.c
|-- tcm.c
|-- thumbee.c
|-- time.c
|-- topology.c
|-- traps.c
|-- unwind.c
|-- v7m.c
|-- vdso.c
|-- vmlinux-xip.lds.S
|-- patch.c
|-- perf_callchain.c
|-- perf_event_v6.c
|-- perf_event_v7.c
|-- perf_event_xscale.c
|-- perf_regs.c
|-- pj4-cp0.c
|-- process.c
|-- psci_smp.c
|-- ptrace.c
|-- reboot.c
|-- reboot.h
|-- relocate_kernel.S
|-- return_address.c
|-- setup.c
|-- signal.c
|-- sigreturn_codes.S
|-- sleep.S
|-- smccc-call.S
|-- smp.c
|-- smp_scu.c
|-- smp_tlb.c
|-- smp_twd.c
|-- stacktrace.c
|-- suspend.c
|-- swp_emulate.c
|-- sys_arm.c
|-- sys_oabi-compat.c
|-- tcm.c
|-- thumbee.c
|-- time.c
|-- topology.c
|-- traps.c
|-- unwind.c
|-- v7m.c
|-- vdso.c
|-- vmlinux-xip.lds.S
|-- vmlinux.lds
|-- vmlinux.lds.S
`-- xscale-cp0.c

arch/arm/common
|-- Kconfig
|-- Makefile
|-- bL_switcher.c
|-- bL_switcher_dummy_if.c
|-- dmabounce.c
|-- firmware.c
|-- icst.c
|-- it8152.c
|-- locomo.c
|-- mcpm_entry.c
|-- mcpm_head.S
|-- mcpm_platsmp.c
|-- sa1111.c
|-- scoop.c
|-- sharpsl_param.c
|-- vlock.S
`-- vlock.h


$ tree arch/arm64 -L 1 | less
arch/arm64
|-- Kconfig
|-- Kconfig.debug
|-- Kconfig.platforms
|-- Makefile
|-- boot
|-- configs
|-- crypto
|-- include
|-- kernel
|-- kvm
|-- lib
|-- mm
|-- net
`-- xen











pcp는 cache 역할.




페이지 캐싱용
active -> inactive

lru ratio?

evictable의 기준은?

putback_lru_page

shrink_lruvec
	

1. zone의 lruvec의 용도는?
2. 모든 할당된 페이지는 lruvec에 들어가나?
	=> 페이지 캐시로 사용되는 페이지들만 들어간다.


함수분석

shrink_zone
	shrink_list
		shrink_inactive_list				// shrink는 정리할 때고, 언제 zone의 lruvec에 들어가나?

lru_add_drain							// 현재 cpu의 lru list에 머물러 있던 페이지들을 zone의 해당 lru list로 옮긴다. 왜? 언제?
	lru_add_drain_cpu(cpu)					// Drain pages out of the cpu's pagevecs.
		activate_page_drain(cpu)			// cpu의 lru list에서 제거하고, active시켜 zone의 lru list에 등록시킨다.
			pagevec_lru_move_fn(pvec, __activate_page, NULL)


add_to_page_cache_lru
	add_to_page_cache
	lru_cache_add_file

lru_cache_add_anon
lru_cache_add_file
lru_cache_add_lru
	__lru_cache_add

__lru_cache_add(page, lru)					// lru에 처음 추가하는 함수
	pagevec *pvec = &get_cpu_var(lru_add_pvecs)[lru];	// pagevec은 page를 vector(덩어리)로 관리하기 위한 구조. (cold는 lruvec에서만 사용)
	if (!pagevec_add(pvec, page))
		__pagevec_lru_add(pvec, lru)






vmap() 대신 vm_map_ram() <- shortly life인 것이 쓰는 게 좋다.
	per-cpu 

purge_fragmented_blocks_allcpus
	목적 말고, 구조…




















Why must I enable the MMU to use the D-Cache but not for the I-Cache?
http://infocenter.arm.com/help/index.jsp?topic=/com.arm.doc.faqs/ka13835.html