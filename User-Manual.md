<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.0 Transitional//EN">
<HTML>
<HEAD>
	<META HTTP-EQUIV="CONTENT-TYPE" CONTENT="text/html; charset=windows-1252">
	<TITLE>RTKLIB&#20181;&#27096;</TITLE>
	<META NAME="GENERATOR" CONTENT="OpenOffice 4.1.8  (Win32)">
	<META NAME="AUTHOR" CONTENT="Tomoji TAKASU">
	<META NAME="CREATED" CONTENT="20130319;22540000">
	<META NAME="CHANGEDBY" CONTENT="Tim Everett">
	<META NAME="CHANGED" CONTENT="20201220;13142333">
	<META NAME="AppVersion" CONTENT="12.0000">
	<META NAME="Company" CONTENT="T.T">
	<META NAME="DocSecurity" CONTENT="0">
	<META NAME="HyperlinksChanged" CONTENT="false">
	<META NAME="LinksUpToDate" CONTENT="false">
	<META NAME="ScaleCrop" CONTENT="false">
	<META NAME="ShareDoc" CONTENT="false">
	<STYLE TYPE="text/css">
	<!--
		@page { size: 8.27in 11.69in; margin-left: 1.18in; margin-right: 1.18in; margin-top: 0.98in; margin-bottom: 0.79in }
		P { margin-bottom: 0.08in; direction: ltr; color: #000000; text-align: justify; widows: 0; orphans: 0 }
		P.western { font-family: "Palatino Linotype", serif; font-size: 9pt }
		P.cjk { font-size: 9pt }
		H1 { margin-top: 0in; margin-bottom: 0in; direction: ltr; color: #000000; text-align: justify; widows: 0; orphans: 0 }
		H1.western { font-family: "Lucida Sans Unicode", serif; font-size: 14pt; font-weight: normal }
		H1.cjk { font-family: "MS ????"; font-size: 14pt; font-weight: normal }
		H1.ctl { font-family: "Times New Roman"; font-size: 10pt; font-weight: normal }
		H2 { margin-top: 0in; margin-bottom: 0in; direction: ltr; color: #000000; text-align: justify; widows: 0; orphans: 0 }
		H2.western { font-family: "Lucida Sans Unicode", serif; font-size: 12pt; font-weight: normal }
		H2.cjk { font-family: "MS ????"; font-size: 12pt; font-weight: normal }
		H2.ctl { font-family: "Times New Roman"; font-size: 10pt; font-weight: normal }
		P.frame-contents-western { font-family: "Palatino Linotype", serif; font-size: 9pt }
		P.frame-contents-cjk { font-size: 9pt }
		A:link { color: #0000ff; so-language: zxx }
	-->
	</STYLE>
</HEAD>
<BODY LANG="en-US" TEXT="#000000" LINK="#0000ff" DIR="LTR">
<DIV TYPE=HEADER>
	<P STYLE="margin-bottom: 0in"><BR>
	</P>
	<P STYLE="margin-bottom: 0.35in"><BR>
	</P>
</DIV>
<TABLE WIDTH=567 BORDER=1 CELLPADDING=9 CELLSPACING=0 STYLE="page-break-before: always">
	<COL WIDTH=464>
	<COL WIDTH=65>
	<TR>
		<TD WIDTH=464 HEIGHT=85>
			<P CLASS="western">  <FONT SIZE=6 STYLE="font-size: 22pt">RTKLIB
			ver. 2.4.2 Manual</FONT></P>
		</TD>
		<TD WIDTH=65>
			<P CLASS="western" ALIGN=CENTER><BR>
			</P>
		</TD>
	</TR>
</TABLE>
<P CLASS="western" ALIGN=RIGHT STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" ALIGN=RIGHT STYLE="margin-bottom: 0in">April  29,
2013</P>
<P CLASS="western" ALIGN=CENTER STYLE="margin-bottom: 0in"><FONT SIZE=2 STYLE="font-size: 11pt">Contents</FONT></P>
<DIV ID="Table of Contents1" DIR="LTR">
	<P ALIGN=LEFT STYLE="margin-top: 0.04in; margin-bottom: 0in"><A HREF="#__RefHeading__24369_755379278">1
	Overview	3</A></P>
	<P ALIGN=LEFT STYLE="margin-top: 0.04in; margin-bottom: 0in"><A HREF="#__RefHeading__24371_755379278">2
	User Requirements	4</A></P>
	<P ALIGN=LEFT STYLE="margin-left: 0.12in; margin-bottom: 0in"><A HREF="#__RefHeading__24373_755379278">2.1
	System Requirements	4</A></P>
	<P ALIGN=LEFT STYLE="margin-left: 0.12in; margin-bottom: 0in"><A HREF="#__RefHeading__24375_755379278">2.2
	License	5</A></P>
	<P ALIGN=LEFT STYLE="margin-top: 0.04in; margin-bottom: 0in"><A HREF="#__RefHeading__24377_755379278">3
	Instructions	6</A></P>
	<P ALIGN=LEFT STYLE="margin-left: 0.12in; margin-bottom: 0in"><A HREF="#__RefHeading__24379_755379278">3.1
	Installation and Uninstallation	6</A></P>
	<P ALIGN=LEFT STYLE="margin-left: 0.12in; margin-bottom: 0in"><A HREF="#__RefHeading__24381_755379278">3.2
	Real-Time Positioning with RTKNAVI	8</A></P>
	<P ALIGN=LEFT STYLE="margin-left: 0.12in; margin-bottom: 0in"><A HREF="#__RefHeading__24383_755379278">3.3
	Configure Input, Output and Log Streams for RTKNAVI	21</A></P>
	<P ALIGN=LEFT STYLE="margin-left: 0.12in; margin-bottom: 0in"><A HREF="#__RefHeading__24385_755379278">3.5
	Configure Positioning Options for RTKNAVI and RTKPOST	32</A></P>
	<P ALIGN=LEFT STYLE="margin-left: 0.12in; margin-bottom: 0in"><A HREF="#__RefHeading__24387_755379278">3.6
	Convert Receiver Raw Data to RINEX with RTKCONV	48</A></P>
	<P ALIGN=LEFT STYLE="margin-left: 0.12in; margin-bottom: 0in"><A HREF="#__RefHeading__24389_755379278">3.7
	View and Plot Solutions with RTKPLOT	52</A></P>
	<P ALIGN=LEFT STYLE="margin-left: 0.12in; margin-bottom: 0in"><A HREF="#__RefHeading__24391_755379278">3.8
	View and Plot Observation Data with RTKPLOT	64</A></P>
	<P ALIGN=LEFT STYLE="margin-left: 0.12in; margin-bottom: 0in"><A HREF="#__RefHeading__24393_755379278">3.9
	Download GNSS Products and Data with RTKGET	71</A></P>
	<P ALIGN=LEFT STYLE="margin-left: 0.12in; margin-bottom: 0in"><A HREF="#__RefHeading__24395_755379278">3.10
	NTRIP Browser	76</A></P>
	<P ALIGN=LEFT STYLE="margin-left: 0.12in; margin-bottom: 0in"><A HREF="#__RefHeading__24397_755379278">3.11
	Use CUI APs of RTKLIB	79</A></P>
	<P ALIGN=LEFT STYLE="margin-top: 0.04in; margin-bottom: 0in"><A HREF="#__RefHeading__24399_755379278">4
	Build APs or Develop User APs with RTKLIB	80</A></P>
	<P ALIGN=LEFT STYLE="margin-left: 0.12in; margin-bottom: 0in"><A HREF="#__RefHeading__24401_755379278">4.1
	Rebuild GUI and CUI APs on Windows	80</A></P>
	<P ALIGN=LEFT STYLE="margin-left: 0.12in; margin-bottom: 0in"><A HREF="#__RefHeading__24403_755379278">4.2
	Build CUI APs	81</A></P>
	<P ALIGN=LEFT STYLE="margin-left: 0.12in; margin-bottom: 0in"><A HREF="#__RefHeading__24405_755379278">4.3
	Develop and Link User APs with RTKLIB	82</A></P>
	<P ALIGN=LEFT STYLE="margin-top: 0.04in; margin-bottom: 0in"><A HREF="#__RefHeading__24407_755379278">Appendix
	A CUI Command References	83</A></P>
	<P ALIGN=LEFT STYLE="margin-left: 0.12in; margin-bottom: 0in"><A HREF="#__RefHeading__24409_755379278">A.1
	RTKRCV	83</A></P>
	<P ALIGN=LEFT STYLE="margin-left: 0.12in; margin-bottom: 0in"><A HREF="#__RefHeading__24411_755379278">A.2
	RNX2RTKP	85</A></P>
	<P ALIGN=LEFT STYLE="margin-left: 0.12in; margin-bottom: 0in"><A HREF="#__RefHeading__24413_755379278">A.3
	POS2KML	87</A></P>
	<P ALIGN=LEFT STYLE="margin-left: 0.12in; margin-bottom: 0in"><A HREF="#__RefHeading__24415_755379278">A.4
	CONVBIN	88</A></P>
	<P ALIGN=LEFT STYLE="margin-left: 0.12in; margin-bottom: 0in"><A HREF="#__RefHeading__24417_755379278">A.5
	STR2STR	90</A></P>
	<P ALIGN=LEFT STYLE="margin-top: 0.04in; margin-bottom: 0in"><A HREF="#__RefHeading__24419_755379278">Appendix
	B File Formats	91</A></P>
	<P ALIGN=LEFT STYLE="margin-left: 0.12in; margin-bottom: 0in"><A HREF="#__RefHeading__24421_755379278">B.1
	Positioning Solution File	91</A></P>
	<P ALIGN=LEFT STYLE="margin-left: 0.12in; margin-bottom: 0in"><A HREF="#__RefHeading__24423_755379278">B.2
	SBAS Log File	94</A></P>
	<P ALIGN=LEFT STYLE="margin-left: 0.12in; margin-bottom: 0in"><A HREF="#__RefHeading__24425_755379278">B.3
	Solution Status File	95</A></P>
	<P ALIGN=LEFT STYLE="margin-left: 0.12in; margin-bottom: 0in"><A HREF="#__RefHeading__24427_755379278">B.4
	Configuration File	98</A></P>
	<P ALIGN=LEFT STYLE="margin-left: 0.12in; margin-bottom: 0in"><A HREF="#__RefHeading__24429_755379278">B.5
	URL List File for GNSS Data	101</A></P>
	<P ALIGN=LEFT STYLE="margin-top: 0.04in; margin-bottom: 0in"><A HREF="#__RefHeading__24431_755379278">Appendix
	C API References	103</A></P>
	<P ALIGN=LEFT STYLE="margin-top: 0.04in; margin-bottom: 0in"><A HREF="#__RefHeading__24433_755379278">Appendix
	D Files and Messages	111</A></P>
	<P ALIGN=LEFT STYLE="margin-left: 0.12in; margin-bottom: 0in"><A HREF="#__RefHeading__24435_755379278">D.1
	Supported RINEX Files	111</A></P>
	<P ALIGN=LEFT STYLE="margin-left: 0.12in; margin-bottom: 0in"><A HREF="#__RefHeading__24437_755379278">D.2
	Supported Receiver Messages	112</A></P>
	<P ALIGN=LEFT STYLE="margin-left: 0.12in; margin-bottom: 0in"><A HREF="#__RefHeading__24439_755379278">D.3
	Supported Signal IDs/Observation Types	114</A></P>
	<P ALIGN=LEFT STYLE="margin-left: 0.12in; margin-bottom: 0in"><A HREF="#__RefHeading__24441_755379278">D.4
	Default Priorities of Multiple Signals	116</A></P>
	<P ALIGN=LEFT STYLE="margin-left: 0.12in; margin-bottom: 0in"><A HREF="#__RefHeading__24443_755379278">D.5
	Receiver Dependent Input Options	118</A></P>
	<P ALIGN=LEFT STYLE="margin-top: 0.04in; margin-bottom: 0in"><A HREF="#__RefHeading__24445_755379278">Appendix
	E Models and Algorithms	119</A></P>
	<P ALIGN=LEFT STYLE="margin-left: 0.12in; margin-bottom: 0in"><A HREF="#__RefHeading__24447_755379278">E.1
	Time System	121</A></P>
	<P ALIGN=LEFT STYLE="margin-left: 0.12in; margin-bottom: 0in"><A HREF="#__RefHeading__24449_755379278">E.2
	Coordinates System	123</A></P>
	<P ALIGN=LEFT STYLE="margin-left: 0.12in; margin-bottom: 0in"><A HREF="#__RefHeading__24451_755379278">E.3
	GNSS Signal Measurement Models	125</A></P>
	<P ALIGN=LEFT STYLE="margin-left: 0.12in; margin-bottom: 0in"><A HREF="#__RefHeading__24453_755379278">E.4
	GNSS Satellite Ephemerides and Clocks	127</A></P>
	<P ALIGN=LEFT STYLE="margin-left: 0.12in; margin-bottom: 0in"><A HREF="#__RefHeading__24455_755379278">E.5
	Troposphere and Ionosphere Models	131</A></P>
	<P ALIGN=LEFT STYLE="margin-left: 0.12in; margin-bottom: 0in"><A HREF="#__RefHeading__24457_755379278">E.6
	Single Point Positioning	134</A></P>
	<P ALIGN=LEFT STYLE="margin-left: 0.12in; margin-bottom: 0in"><A HREF="#__RefHeading__24459_755379278">E.7
	Kinematic, Static and Moving-Baseline	138</A></P>
	<P ALIGN=LEFT STYLE="margin-top: 0.04in; margin-bottom: 0in"><A HREF="#__RefHeading__24461_755379278">Appendix
	F GNSS Signal Specifications	147</A></P>
	<P ALIGN=LEFT STYLE="margin-top: 0.04in; margin-bottom: 0in"><A HREF="#__RefHeading__24463_755379278">References	150</A></P>
</DIV>
<P CLASS="western" ALIGN=CENTER STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<H1 CLASS="western" STYLE="page-break-before: always"><A NAME="__RefHeading__24369_755379278"></A><A NAME="_Toc156891114"></A><A NAME="_Toc352540047"></A><A NAME="_Toc240041961"></A><A NAME="_Toc239994127"></A><A NAME="_Toc239934867"></A><A NAME="_Toc239934754"></A>
1	Overview</H1>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in">RTKLIB is an open
source program package for standard and precise positioning with GNSS
(global navigation satellite system). RTKLIB consists of a portable
program library and several APs (application programs) utilizing the
library. The features of RTKLIB are:</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<OL>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">	It supports
	standard and precise positioning algorithms with:</P>
</OL>
<P CLASS="western" STYLE="margin-left: 0.29in; margin-bottom: 0in">GPS
<SUP>[1][2][3]</SUP>, GLONASS <SUP>[4]</SUP>, Galileo <SUP>[5]</SUP>,
QZSS <SUP>[6]</SUP>, BeiDou <SUP>[7]</SUP> and SBAS <SUP>[8]</SUP></P>
<OL START=2>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">	It supports
	various positioning modes with GNSS for both real-time- and
	post-processing:</P>
</OL>
<P CLASS="western" STYLE="margin-left: 0.29in; margin-bottom: 0in">Single,
DGPS/DGNSS, Kinematic, Static, Moving-Baseline, Fixed, PPP-Kinematic,
PPP-Static and PPP-Fixed.</P>
<OL START=3>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">	It supports many
	standard formats and protocols for GNSS:</P>
</OL>
<P CLASS="western" STYLE="margin-left: 0.29in; margin-bottom: 0in">RINEX
2.10 <SUP>[9]</SUP>, 2.11 <SUP>[10]</SUP>, 2.12 <SUP>[11]</SUP>
OBS/NAV/GNAV/HNAV/LNAV/QNAV, RINEX 3.00 <SUP>[12]</SUP>, 3.01 <SUP>[13]</SUP>,
3.02 <SUP>[14]</SUP> OBS/NAV, RINEX 3.02 CLK <SUP>[15]</SUP>, RTCM
ver.2.3 <SUP>[16]</SUP>, RTCM ver.3.1 (with amendment 1-5) <SUP>[17]</SUP>,
RTCM ver.3.2 <SUP>[18]</SUP>, BINEX <SUP>[19]</SUP>, NTRIP 1.0 <SUP>[20]</SUP>,
NMEA 0183 <SUP>[21]</SUP>, SP3-c <SUP>[22]</SUP>, ANTEX 1.4 <SUP>[23]</SUP>,
IONEX 1.0 <SUP>[24]</SUP>, NGS PCV <SUP>[25]</SUP> and EMS 2.0 <SUP>[26]</SUP>
(refer Appendix D.1 and D.2 for details).</P>
<OL START=4>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">	It supports
	several GNSS receivers' proprietary messages:</P>
</OL>
<P CLASS="western" STYLE="margin-left: 0.29in; margin-bottom: 0in">NovAtel
<SUP>[27]</SUP>: OEM4/V/6, OEM3, OEMStar, Superstar II, Hemisphere
<SUP>[28]</SUP>: Eclipse, Crescent, u-blox <SUP>[29]</SUP>:
LEA-4T/5T/6T, SkyTraq <SUP>[30]</SUP>: S1315F, JAVAD <SUP>[31]</SUP>
GRIL/GREIS, Furuno <SUP>[32]</SUP> GW-10-II/III and NVS  <SUP>[33]
</SUP>NV08C BINR  (refer Appendix D.2 for details).</P>
<OL START=5>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">	It supports
	external communication via:</P>
</OL>
<P CLASS="western" STYLE="margin-left: 0.29in; margin-bottom: 0in">Serial,
TCP/IP, NTRIP, local log file (record and playback) and FTP/HTTP
(automatic download).</P>
<OL START=6>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">	It provides many
	library functions and APIs (application program interfaces):</P>
</OL>
<P CLASS="western" STYLE="margin-left: 0.29in; margin-bottom: 0in">Satellite
and navigation system functions, matrix and vector functions, time
and string functions, coordinates transformation, input and output
functions, debug trace functions, platform dependent functions,
positioning models, atmosphere models, antenna models, earth tides
models, geoid models, datum transformation, RINEX functions,
ephemeris and clock functions, precise ephemeris and clock functions,
receiver raw data functions, RTCM functions, solution functions,
Google Earth <SUP>[34] </SUP>KML converter, SBAS functions, options
functions, stream data input and output functions, integer ambiguity
resolution, standard positioning, precise positioning,
post-processing positioning, stream server functions, RTK server
functions, downloader functions.</P>
<OL START=7>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">	It includes the
	following GUI (graphical user interface) and CUI (command-line user
	interface) APs. () shows the section describing the instruction for
	each AP in the manual.</P>
</OL>
<P CLASS="western" STYLE="margin-left: 0.29in; margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-left: 0.29in; margin-bottom: 0in"><BR>
</P>
<DL>
	<DD>
	<TABLE WIDTH=553 BORDER=1 BORDERCOLOR="#00000a" CELLPADDING=7 CELLSPACING=1 FRAME=HSIDES RULES=ROWS>
		<COL WIDTH=15>
		<COL WIDTH=166>
		<COL WIDTH=120>
		<COL WIDTH=120>
		<COL WIDTH=57>
		<THEAD>
			<TR>
				<TD WIDTH=15 HEIGHT=4>
					<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
					</P>
				</TD>
				<TD WIDTH=166>
					<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Function</P>
				</TD>
				<TD WIDTH=120>
					<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">GUI
					AP</P>
				</TD>
				<TD WIDTH=120>
					<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">CUI
					AP</P>
				</TD>
				<TD WIDTH=57>
					<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Notes</P>
				</TD>
			</TR>
		</THEAD>
		<TBODY>
			<TR>
				<TD WIDTH=15 HEIGHT=17>
					<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">(a)</P>
				</TD>
				<TD WIDTH=166>
					<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">AP
					Launcher</P>
				</TD>
				<TD WIDTH=120>
					<P CLASS="western" ALIGN=JUSTIFY STYLE="margin-bottom: 0in; widows: 0; orphans: 0">
					RTKLAUNCH</P>
					<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">(3.1)</P>
				</TD>
				<TD WIDTH=120>
					<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">-</P>
				</TD>
				<TD WIDTH=57>
					<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
					</P>
				</TD>
			</TR>
			<TR>
				<TD WIDTH=15 HEIGHT=17>
					<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">(b)</P>
				</TD>
				<TD WIDTH=166>
					<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Real-Time
					Positioning</P>
				</TD>
				<TD WIDTH=120>
					<P CLASS="western" ALIGN=JUSTIFY STYLE="margin-bottom: 0in; widows: 0; orphans: 0">
					RTKNAVI</P>
					<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">(3.2,
					3.3, 3.5)</P>
				</TD>
				<TD WIDTH=120>
					<P CLASS="western" ALIGN=JUSTIFY STYLE="margin-bottom: 0in; widows: 0; orphans: 0">
					RTKRCV</P>
					<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">(3.11,
					A.1)</P>
				</TD>
				<TD WIDTH=57>
					<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
					</P>
				</TD>
			</TR>
			<TR>
				<TD WIDTH=15 HEIGHT=17>
					<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">(c)</P>
				</TD>
				<TD WIDTH=166>
					<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Communication
					Server</P>
				</TD>
				<TD WIDTH=120>
					<P CLASS="western" ALIGN=JUSTIFY STYLE="margin-bottom: 0in; widows: 0; orphans: 0">
					STRSVR,</P>
					<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">(3.3)</P>
				</TD>
				<TD WIDTH=120>
					<P CLASS="western" ALIGN=JUSTIFY STYLE="margin-bottom: 0in; widows: 0; orphans: 0">
					STR2STR</P>
					<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">(3.11,
					A.5)</P>
				</TD>
				<TD WIDTH=57>
					<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
					</P>
				</TD>
			</TR>
			<TR>
				<TD WIDTH=15 HEIGHT=17>
					<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">(d)</P>
				</TD>
				<TD WIDTH=166>
					<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Post-Processing
					Analysis</P>
				</TD>
				<TD WIDTH=120>
					<P CLASS="western" ALIGN=JUSTIFY STYLE="margin-bottom: 0in; widows: 0; orphans: 0">
					RTKPOST</P>
					<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">(3.4,
					3.5)</P>
				</TD>
				<TD WIDTH=120>
					<P CLASS="western" ALIGN=JUSTIFY STYLE="margin-bottom: 0in; widows: 0; orphans: 0">
					RNX2RTKP</P>
					<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">(3.11,
					A.2)</P>
				</TD>
				<TD WIDTH=57>
					<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
					</P>
				</TD>
			</TR>
			<TR>
				<TD WIDTH=15 HEIGHT=17>
					<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">(e)</P>
				</TD>
				<TD WIDTH=166>
					<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">RINEX
					Converter</P>
				</TD>
				<TD WIDTH=120>
					<P CLASS="western" ALIGN=JUSTIFY STYLE="margin-bottom: 0in; widows: 0; orphans: 0">
					RTKCONV</P>
					<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">(3.6)</P>
				</TD>
				<TD WIDTH=120>
					<P CLASS="western" ALIGN=JUSTIFY STYLE="margin-bottom: 0in; widows: 0; orphans: 0">
					CONVBIN</P>
					<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">(3.11,
					A.4)</P>
				</TD>
				<TD WIDTH=57>
					<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
					</P>
				</TD>
			</TR>
			<TR>
				<TD WIDTH=15 HEIGHT=17>
					<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">(f)</P>
				</TD>
				<TD WIDTH=166>
					<P CLASS="western" ALIGN=JUSTIFY STYLE="margin-bottom: 0in; widows: 0; orphans: 0">
					Plot Solutions and</P>
					<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Observation
					Data</P>
				</TD>
				<TD WIDTH=120>
					<P CLASS="western" ALIGN=JUSTIFY STYLE="margin-bottom: 0in; widows: 0; orphans: 0">
					RTKPLOT</P>
					<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">(3.7,
					3.8)</P>
				</TD>
				<TD WIDTH=120>
					<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">-</P>
				</TD>
				<TD WIDTH=57>
					<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
					</P>
				</TD>
			</TR>
			<TR>
				<TD WIDTH=15 HEIGHT=17>
					<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">(g)</P>
				</TD>
				<TD WIDTH=166>
					<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Downloader
					for GNSS Products and Data</P>
				</TD>
				<TD WIDTH=120>
					<P CLASS="western" ALIGN=JUSTIFY STYLE="margin-bottom: 0in; widows: 0; orphans: 0">
					RTKGET</P>
					<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">(3.9)</P>
				</TD>
				<TD WIDTH=120>
					<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">-</P>
				</TD>
				<TD WIDTH=57>
					<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
					</P>
				</TD>
			</TR>
			<TR>
				<TD WIDTH=15 HEIGHT=16>
					<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">(h)</P>
				</TD>
				<TD WIDTH=166>
					<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">NTRIP
					Browser</P>
				</TD>
				<TD WIDTH=120>
					<P CLASS="western" ALIGN=JUSTIFY STYLE="margin-bottom: 0in; widows: 0; orphans: 0">
					SRCTBLBROWS</P>
					<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">(3.10)</P>
				</TD>
				<TD WIDTH=120>
					<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">-</P>
				</TD>
				<TD WIDTH=57>
					<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
					</P>
				</TD>
			</TR>
		</TBODY>
	</TABLE>
</DL>
<P CLASS="western" STYLE="margin-left: 0.29in; margin-bottom: 0in"><BR>
</P>
<OL START=8>
	<LI><P STYLE="margin-bottom: 0in">	All of the executable binary APs
	for Windows are included in the package as well as whole source
	programs of the library and the APs.</P>
</OL>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><IMG SRC="manual_html_63bbdc8.png" ALIGN=BOTTOM WIDTH=560 HEIGHT=315 BORDER=0></P>
<P CLASS="western" ALIGN=CENTER STYLE="margin-bottom: 0in">RTKLIB GUI
APs on Windows 7</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<H1 CLASS="western"><A NAME="__RefHeading__24371_755379278"></A><A NAME="_Toc352540048"></A><A NAME="_Toc240041962"></A><A NAME="_Toc239994128"></A><A NAME="_Toc239934868"></A><A NAME="_Toc239934755"></A>
2	User Requirements</H1>
<H2 CLASS="western"><A NAME="__RefHeading__24373_755379278"></A><A NAME="_Toc352540049"></A>
2.1	System Requirements</H2>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in">The executable binary
GUI and CUI APs included in the package require Microsoft Windows
<SUP>[35]</SUP> environment. On the other OS or environment, you have
to compile and build CUI APs by yourself.</P>
<P CLASS="western" STYLE="margin-bottom: 0in">All of the library
functions and APIs were written in ANSI C (C89). The library
internally uses winsock and WIN32 thread for Windows with the
compiler option -DWIN32 and the standard socket and pthread (POSIX
thread) for Linux/UNIX without any option. By setting the compiler
option -DLAPACK or -DMKL, the library uses LAPACK/BLAS <SUP>[36]</SUP>
or Intel MKL <SUP>[37]</SUP> for fast matrix computation.</P>
<P CLASS="western" STYLE="margin-bottom: 0in">The CUI APs were also
written in ANSI C. The library and CUI APs can be built on many
environments like gcc on Linux. The GUI APs were written in C++ and
utilize Embarcadero/Borland VCL (visual component library) <SUP>[38] 
</SUP>for GUI toolkits. All of the executable binary APs in the
package were built by Embarcadero C++ builder XE2 Starter Edition on
Windows 7.</P>
<P CLASS="western" STYLE="margin-bottom: 0in">The executable GUI APs
were tested on Windows 7 (64bit). The CUI APs were also built and
tested on Ubuntu <SUP>[39]</SUP> 11.04 Linux and x86 CPU.</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in">Notes: Previous
versions of RTKLIB until ver. 2.4.1 were built by a free edition of
Borland C++ (Turbo C++ 2006). Turbo C++, however, is no longer
supported in ver. 2.4.2 because of type incompatibility problem of
GUI strings between ver.2.4.2 and the previous ones.</P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
<BR>
</P>
<H2 CLASS="western" STYLE="page-break-before: always"><A NAME="__RefHeading__24375_755379278"></A><A NAME="_Toc352540050"></A>
2.2	License</H2>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in">The RTKLIB software
package is distributed under the following BSD 2-clause license <SUP>[40]</SUP>
and additional two exclusive clauses. Users are permitted to develop,
produce or sell their own non-commercial or commercial products
utilizing, linking or including RTKLIB as long as they comply with
the license.</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in">Notes: Previous
versions of RTKLIB until ver. 2.4.1 had been distributed under GPLv3
<SUP>[59]</SUP>  license.</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in">--------------------------------------------------------------------------------------------------------------------------------------------</P>
<P CLASS="western" ALIGN=CENTER STYLE="margin-bottom: 0in">Copyright
(c) 2007-2013, T. Takasu, All rights reserved.</P>
<P CLASS="western" ALIGN=CENTER STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in">Redistribution and use
in source and binary forms, with or without modification, are
permitted provided that the following conditions are met:</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<UL>
	<LI><P STYLE="margin-bottom: 0in">	Redistributions of source code
	must retain the above copyright notice, this list of conditions and
	the following disclaimer.</P>
	<LI><P STYLE="margin-bottom: 0in">	Redistributions in binary form
	must reproduce the above copyright notice, this list of conditions
	and the following disclaimer in the documentation and/or other
	materials provided with the distribution.</P>
	<LI><P STYLE="margin-bottom: 0in">	The software package includes
	some companion executive binaries or shared libraries necessary to
	execute APs on Windows. These licenses succeed to the original ones
	of these software. 
	</P>
</UL>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in">THIS SOFTWARE IS
PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS &quot;AS IS&quot;
AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO,
THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A
PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT
HOLDER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT,
INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING,
BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS
OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED
AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT
LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY
WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE
POSSIBILITY OF SUCH DAMAGE.</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<H1 CLASS="western" STYLE="page-break-before: always"><A NAME="__RefHeading__24377_755379278"></A><A NAME="_Toc352540051"></A><A NAME="_Toc240041963"></A><A NAME="_Toc239994129"></A><A NAME="_Toc239934869"></A><A NAME="_Toc239934756"></A>
3	Instructions</H1>
<H2 CLASS="western"><A NAME="__RefHeading__24379_755379278"></A><A NAME="_Toc352540052"></A><A NAME="_Toc240041964"></A><A NAME="_Toc239994130"></A><A NAME="_Toc239934870"></A><A NAME="_Toc239934757"></A>
3.1	Installation and Uninstallation</H2>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<OL>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">Extract the
	program package <FONT FACE="Courier New, serif"><B>rtklib_&lt;ver&gt;.zip</B></FONT>
	or <FONT FACE="Courier New, serif"><B>rtklib_&lt;ver&gt;_bin.zip </B></FONT>to
	appropriate directory <FONT FACE="Courier New, serif"><B>&lt;install
	dir&gt;</B></FONT><B> </B>(<FONT FACE="Courier New, serif"><B>&lt;ver&gt;</B></FONT><B>
	</B>indicates the version number). The RTKLIB directory structure is
	as follows.</P>
</OL>
<P CLASS="western" STYLE="margin-left: 0.28in; margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-left: 0.13in; margin-bottom: 0in; line-height: 0.22in">
<FONT FACE="Courier New, serif"><B>rtklib_&lt;ver&gt;</B></FONT></P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in; line-height: 0.22in">
<FONT FACE="Courier New, serif"><B>\src</B></FONT>			: Source
programs of RTKLIB library *</P>
<P CLASS="western" STYLE="margin-left: 0.63in; margin-bottom: 0in; line-height: 0.22in">
<FONT FACE="Courier New, serif"><B>\rcv			</B></FONT>: Source
programs depending on GPS/GNSS receivers *</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in; line-height: 0.22in">
<FONT FACE="Courier New, serif"><B>\bin</B></FONT>			: Executable
binary APs and DLLs for Windows</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in; line-height: 0.22in">
<FONT FACE="Courier New, serif"><B>\data</B></FONT>			: Sample data
for APs</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in; line-height: 0.22in">
<FONT FACE="Courier New, serif"><B>\app			</B></FONT>: Build
environment for APs *</P>
<P CLASS="western" STYLE="margin-left: 0.63in; margin-bottom: 0in; line-height: 0.22in">
<FONT FACE="Courier New, serif"><SPAN LANG="da-DK"><B>\rtknavi		</B></SPAN></FONT><SPAN LANG="da-DK">:
RTKNAVI</SPAN><SPAN LANG="da-DK"> 	(GUI) *</SPAN></P>
<P CLASS="western" STYLE="margin-left: 0.63in; margin-bottom: 0in; line-height: 0.22in">
<FONT FACE="Courier New, serif"><SPAN LANG="da-DK"><B>\rtknavi_mkl		</B></SPAN></FONT><SPAN LANG="da-DK">:
RTKNAVI_MKL</SPAN><SPAN LANG="da-DK"> 	(GUI) *</SPAN></P>
<P CLASS="western" STYLE="margin-left: 0.63in; margin-bottom: 0in; line-height: 0.22in">
<FONT FACE="Courier New, serif"><SPAN LANG="da-DK"><B>\strsvr			</B></SPAN></FONT><SPAN LANG="da-DK">:
STRSVR</SPAN><SPAN LANG="da-DK"> 		(GUI) *</SPAN></P>
<P CLASS="western" STYLE="margin-left: 0.63in; margin-bottom: 0in; line-height: 0.22in">
<FONT FACE="Courier New, serif"><SPAN LANG="da-DK"><B>\rtkpost		</B></SPAN></FONT><SPAN LANG="da-DK">:
RTKPOST</SPAN><SPAN LANG="da-DK"> 	(GUI) *</SPAN></P>
<P CLASS="western" STYLE="margin-left: 0.63in; margin-bottom: 0in; line-height: 0.22in">
<FONT FACE="Courier New, serif"><SPAN LANG="da-DK"><B>\rtkpost_mkl		</B></SPAN></FONT><SPAN LANG="da-DK">:
RTKPOST_MKL 	(GUI) *</SPAN></P>
<P CLASS="western" STYLE="margin-left: 0.63in; margin-bottom: 0in; line-height: 0.22in">
<FONT FACE="Courier New, serif"><SPAN LANG="da-DK"><B>\rtkplot		</B></SPAN></FONT><SPAN LANG="da-DK">:
RTKPLOT 	(GUI) *</SPAN></P>
<P CLASS="western" STYLE="margin-left: 0.63in; margin-bottom: 0in; line-height: 0.22in">
<FONT FACE="Courier New, serif"><SPAN LANG="da-DK"><B>\rtkconv		</B></SPAN></FONT><SPAN LANG="da-DK">:
RTKCONV 	(GUI) *</SPAN></P>
<P CLASS="western" STYLE="margin-left: 0.63in; margin-bottom: 0in; line-height: 0.22in">
<FONT FACE="Courier New, serif"><SPAN LANG="da-DK"><B>\srctblbrows</B></SPAN></FONT><SPAN LANG="da-DK">
		: NTRIP Browser 	(GUI) *</SPAN></P>
<P CLASS="western" STYLE="margin-left: 0.63in; margin-bottom: 0in; line-height: 0.22in">
<FONT FACE="Courier New, serif"><SPAN LANG="da-DK"><B>\rtkget	</B></SPAN></FONT><SPAN LANG="da-DK">
		: RTKGET 	(GUI) *</SPAN></P>
<P CLASS="western" STYLE="margin-left: 0.63in; margin-bottom: 0in; line-height: 0.22in">
<FONT FACE="Courier New, serif"><SPAN LANG="da-DK"><B>\rtklaunch</B></SPAN></FONT><SPAN LANG="da-DK">		:
RTKLAUNCH 	(GUI) *</SPAN></P>
<P CLASS="western" STYLE="margin-left: 0.63in; margin-bottom: 0in; line-height: 0.22in">
<FONT FACE="Courier New, serif"><SPAN LANG="da-DK"><B>\rtkrcv	</B></SPAN></FONT><SPAN LANG="da-DK">		:
RTKRCV 	(CUI) *</SPAN></P>
<P CLASS="western" STYLE="margin-left: 0.63in; margin-bottom: 0in; line-height: 0.22in">
<FONT FACE="Courier New, serif"><SPAN LANG="da-DK"><B>\rnx2rtkp</B></SPAN></FONT><SPAN LANG="da-DK">		:
RNX2RTKP 	(CUI) *</SPAN></P>
<P CLASS="western" STYLE="margin-left: 0.63in; margin-bottom: 0in; line-height: 0.22in">
<FONT FACE="Courier New, serif"><SPAN LANG="da-DK"><B>\pos2kml		</B></SPAN></FONT><SPAN LANG="da-DK">:
POS2KML 	</SPAN><SPAN LANG="da-DK">(CUI) *</SPAN></P>
<P CLASS="western" STYLE="margin-left: 0.63in; margin-bottom: 0in; line-height: 0.22in">
<FONT FACE="Courier New, serif"><SPAN LANG="da-DK"><B>\convbin		</B></SPAN></FONT><SPAN LANG="da-DK">:
CONVBIN 	(CUI) *</SPAN></P>
<P CLASS="western" STYLE="margin-left: 0.63in; margin-bottom: 0in; line-height: 0.22in">
<FONT FACE="Courier New, serif"><SPAN LANG="da-DK"><B>\str2str		</B></SPAN></FONT><SPAN LANG="da-DK">:
STR2STR 	(CUI) *</SPAN></P>
<P CLASS="western" STYLE="margin-left: 0.63in; margin-bottom: 0in; line-height: 0.22in">
<FONT FACE="Courier New, serif"><SPAN LANG="da-DK"><B>\appcmn			</B></SPAN></FONT><SPAN LANG="da-DK">:
</SPAN>Common routines for GUI APs *</P>
<P CLASS="western" STYLE="margin-left: 0.63in; margin-bottom: 0in; line-height: 0.22in">
<FONT FACE="Courier New, serif"><B>\icon			</B></FONT>: Icon data for
GUI APs *</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in; line-height: 0.22in">
<FONT FACE="Courier New, serif"><B>\lib			</B></FONT>: Libraries
generation environment*</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in; line-height: 0.22in">
<FONT FACE="Courier New, serif"><B>\test			</B></FONT>: Test program
and data *</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in; line-height: 0.22in">
<FONT FACE="Courier New, serif"><B>\util</B></FONT><FONT FACE="&#65325;&#65331; &#26126;&#26397;, serif">			</FONT>:
Utilities *</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in; line-height: 0.22in">
<FONT FACE="Courier New, serif"><B>\doc			</B></FONT>: Document files</P>
<P CLASS="western" ALIGN=RIGHT STYLE="margin-left: 0.38in; margin-bottom: 0in">
<BR>
</P>
<P CLASS="western" ALIGN=RIGHT STYLE="margin-left: 0.38in; margin-bottom: 0in">
* Not included in the binary package <FONT FACE="Courier New, serif"><B>rtklib_&lt;ver&gt;_bin.zip</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<OL START=2>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">Create the
	shot-cuts of the GUI AP executable binaries in <FONT FACE="Courier New, serif"><B>&lt;install
	dir&gt;\rtklib_&lt;ver&gt;\bin</B></FONT>. To execute CUI APs, add
	<FONT FACE="Courier New, serif"><B>&lt;install dir&gt;\rtklib_&lt;ver&gt;\bin</B></FONT>
	to the command path.</P>
</OL>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<OL START=3>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">The GUI and CUI
	APs in RTKLIB never utilize the Windows registry. To uninstall the
	package, simply delete the whole files and directories in the
	installed directory.</P>
</OL>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<OL START=4>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">Optional settings
	for GUI APs are saved in INI files (*.ini) usually placed in the
	directory <FONT FACE="Courier New, serif"><B>&lt;install
	dir&gt;\rtklib_&lt;ver&gt;\bin</B></FONT>. Note that the directory
	for the INI files is changed in ver. 2.4.2. To succeed your optional
	settings for the previous version RTKLIB APs, please copy the INI
	files (*.ini) in <FONT FACE="Courier New, serif"><B>c:\Windows</B></FONT>
	to the directory <FONT FACE="Courier New, serif"><B>&lt;install
	dir&gt;\rtklib_&lt;ver&gt;\bin</B></FONT>.</P>
</OL>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<OL START=5>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">Some GUI APs
	(RTKCONV, RTKPOST, RTKNAVI, RTKGET and STRSVR) can be executed with
	the command line option <FONT FACE="Courier New, serif"><B>-i
	&lt;inifile&gt;.ini </B></FONT>to select an alternative INI file for
	another optional settings. You can switch options for such APs by
	using the command line option as well as the option <FONT FACE="Courier New, serif"><B>-t
	&lt;title&gt; </B></FONT>to change the window title. So you can
	configure multiple short-cuts for the same GUI AP with different
	options by setting the properties of these short-cuts.</P>
</OL>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<OL START=6>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">To use RTKPOST_MKL
	or RTKNAVI_MKL, which is the Intel-MLK-library-linked version
	RTKPOST or RTKNAVI for faster matrix computation on multiple-core
	CPU or multiple-processor PCs, please set the Windows environment
	variable <FONT FACE="Courier New, serif"><B>OMP_NUM_THREADS</B></FONT>
	to <FONT FACE="Courier New, serif"><B>2</B></FONT>, <FONT FACE="Courier New, serif"><B>4</B></FONT>
	or <FONT FACE="Courier New, serif"><B>8</B></FONT> according to the
	number of the CPU cores. That enables multi-threading matrix
	computation in order to shorten processing time.</P>
</OL>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<OL START=7>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">To execute GUI APs
	easily, an AP launcher application RTKLAUNCH is added in ver. 2.4.2.
	To run RTKLAUNCH, execute <FONT FACE="Courier New, serif"><B>&lt;install
	dir&gt;\rtklib_&lt;ver&gt;\bin\rtklaunch.exe</B></FONT>. You can
	click AP icons in the RTKLAUNCH window or select pop-up menus at the
	task-tray-icon in order to execute RTKLIB APs. RTKLAUNCH accepts the
	option <FONT FACE="Courier New, serif"><B>-mkl</B></FONT> to launch
	RTKPOST_MKL and RTKNAVI_MKL instead of RTKPOST and RTKNAVI, and the
	option <FONT FACE="Courier New, serif"><B>-tray</B></FONT> to start
	the launcher as a task-tray-icon.</P>
</OL>
<P CLASS="western" ALIGN=CENTER STYLE="margin-left: 0.25in; margin-bottom: 0in">
<BR>
</P>
<P CLASS="western" ALIGN=CENTER STYLE="margin-left: 0.25in; margin-bottom: 0in">
<BR>
</P>
<P CLASS="western" ALIGN=CENTER STYLE="margin-left: 0.25in; margin-bottom: 0in">
<BR>
</P>
<P CLASS="western" ALIGN=CENTER STYLE="margin-left: 0.25in; margin-bottom: 0in">
<BR>
</P>
<P CLASS="western" ALIGN=CENTER STYLE="margin-left: 0.25in; margin-bottom: 0in">
<IMG SRC="manual_html_m3de7d4eb.png" ALIGN=BOTTOM WIDTH=247 HEIGHT=63 BORDER=0></P>
<P CLASS="western" ALIGN=CENTER STYLE="margin-left: 0.25in; margin-bottom: 0in">
Figure 3.1-1   RTKLAUNCH window and launcher icons for APs</P>
<H2 CLASS="western" STYLE="page-break-before: always"><A NAME="__RefHeading__24381_755379278"></A><A NAME="_Toc352540053"></A><A NAME="_Toc240041965"></A><A NAME="_Toc239994131"></A><A NAME="_Toc239934871"></A><A NAME="_Toc239934758"></A>
3.2	Real-Time Positioning with RTKNAVI</H2>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in">An real-time
positioning AP RTKNAVI inputs raw observation data of GPS/GNSS
receivers and execute navigation processing in real-time. By setting
the positioning mode to Kinematic and configuring the rover and the
base station receiver data inputs, RTK-GPS/GNSS is enabled with OTF
(on-the-fly) integer ambiguity resolution.</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<OL>
	<LI><P STYLE="margin-bottom: 0in">Execute the binary AP file
	<FONT FACE="Courier New, serif"><B>&lt;install
	dir&gt;\rtklib_&lt;ver&gt;\bin\rtknavi.exe</B></FONT>. (double-click
	the icon or full in the  path in the command console) You can see
	the main window of RTKNAVI.<FONT FACE="Courier New, serif"><B> </B></FONT>You
	can also execute <FONT FACE="Courier New, serif"><B>&lt;install
	dir&gt;\rtklib_&lt;ver&gt;\bin\rtknavi_mkl.exe</B></FONT> instead<FONT FACE="Courier New, serif"><B>.</B></FONT></P>
</OL>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"> 
<IMG SRC="manual_html_7c3f07bc.png" ALIGN=BOTTOM WIDTH=310 HEIGHT=227 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><BR>
</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><BR>
</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in">Figure 3.2-1   Main Window
of RTKNAVI</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<OL START=2>
	<LI><P STYLE="margin-bottom: 0in">The following figure shows the
	data flow of RTKNAVI. You have to set up Input Streams, Output
	Streams (optional) and Log Streams (optional) for real-time
	positioning. Refer 3.3 Configure Input, Output and Log Streams for
	RTKNAVI for several sample configurations of these streams.</P>
</OL>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
<BR>
</P>
<P STYLE="margin-bottom: 0in; page-break-before: always"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><IMG SRC="manual_html_7c3f07bc.png" ALIGN=LEFT HSPACE=12 WIDTH=135 HEIGHT=99 BORDER=0><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in">Figure 3.2-2   Data Flow
of RTKNAVI</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<OL START=3>
	<LI><P STYLE="margin-bottom: 0in">For real-time positioning with
	RTKNAVI, you have to input the raw observation data and satellite
	ephemerides from the GPS/GNSS receivers. To set the input stream,
	push the button   I   upper center in the main window. You can see
	the &quot;Input Streams&quot; dialog.<BR><BR>
	</P>
</OL>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><IMG SRC="manual_html_m587867.png" ALIGN=BOTTOM WIDTH=330 HEIGHT=216 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in">Figure 3.2-3   Input
Streams Dialog of RTKNAVI</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><BR>
</P>
<OL START=4>
	<LI><P STYLE="margin-bottom: 0in">Check and set the stream type of
	Rover, Base-station or Correction in the dialog. If you set the
	&quot;Positioning Mode&quot; option &quot;Single&quot;, the input
	streams for &quot;Base-station&quot; and &quot;Correction&quot; are
	not required. The stream types can be selected from the following
	options.</P>
</OL>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">(a) Serial		:
Input data from a serial port (RS232C or USB)<BR>(b) TCP Client		:
Connect to a TCP server and input data via the TCP connection<BR>(c)
TCP Server		: Accept a TCP client connection and input data via the
TCP connection<BR>(d) NTRIP Client	: Connect to a NTRIP caster  <SUP>[20]</SUP>
and input data via the NTRIP. <BR>			 NRTK (network RTK) server
supporting NTRIP and RTCM 2/3 can<BR>			 also be used for the
base-station via Internet.<BR>(e) File		: Input data from a log
file.<BR>(f) FTP		: Input data after downloading a file by FTP (Only
for Correction)<BR>(g) HTTP		: Input data after downloading a file by
HTTP (Only for Correction)</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">You have to select
the stream data format from the following options with the pull down
menu under &quot;Format&quot;. Refer Appendix D.2 for supported
messages by RTKLIB. You shall configure your GPS/GNSS receivers to
output at least GPS/GNSS observation data and navigation data
(ephemerides). For detailed operation for the receiver settings,
refer the appropriate manuals for the GPS/GNSS receivers.</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">(a) RTCM2		: RTCM
2.3<BR>(b) RTCM3		: RTCM 3.0, 3.1 (with amendment 1-5) and 3.2<BR>(c)
NovAtel OEM6	: NovAtel OEM4/V/6 and OEMStar binary format<BR>(d)
NovAtel OEM3	: NovAtel OEM3 (Millennium) binary format<BR>(e)
u-blox		: u-blox LEA-4T, 5T and 6T binary format<BR>(f) Superstar
II		: NovAtel Superstar II binary format<BR>(g) Hemisphere		:
Hemisphere Crescent/Eclipse binary format<BR>(h) SkyTraq		: SkyTraq
S1315F binary format<BR>(i) GW10		: Furuno GW-10-II/III binary
format<BR>(j) Javad		: JAVAD GRIL/GREIS binary format<BR>(k) NVS
BINR		: NVS NV08C BINR format<BR>(l) BINEX		: BINEX format (only
supports big-endian, forward, regular CRC)<BR>(m) SP3		: SP3 precise
ephemeris (only for Correction)</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<OL START=5>
	<LI><P STYLE="margin-bottom: 0in">If you select &quot;Serial&quot;
	as the stream type, push  ...  button under &quot;Opt&quot; label to
	set the options of &quot;Port&quot; selection, &quot;Bit-rate&quot;,
	&quot;Byte size&quot;, &quot;Parity&quot;, number of &quot;Stop
	bits&quot; and &quot;Flow Control&quot; with the &quot;Serial
	Options&quot; dialog.</P>
</OL>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><IMG SRC="manual_html_7252cff1.png" ALIGN=BOTTOM WIDTH=261 HEIGHT=122 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in">Figure 3.2-4   Serial
Option Dialog of RTKNAVI</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><BR>
</P>
<OL START=6>
	<LI><P STYLE="margin-bottom: 0in">In case of selecting &quot;Serial&quot;,
	&quot;TCP Client&quot; or &quot;TCP Server&quot; as the stream type,
	you can configure the startup and shutdown commands to be sent to
	the GPS/GNSS receiver through the stream. To set up the commands,
	push   ...  button under the &quot;Cmd&quot; label. Fill in commands
	in the text fields in the &quot;Serial/TCP Commands&quot; dialog. If
	you do not check &quot;Commands at startup&quot; or &quot;Commands
	at shutdown&quot;, the startup or shutdown command is not sent to
	the receiver. You can also load the commands from a command file by
	pushing  Load...  button or save the commands to a command file with
	 Save...  button. A command file is just a text file including
	startup commands and shutdown commands separated by a line starting
	with &quot;@&quot;. Sample command files for some typical GPS/GNSS
	receivers are found at <FONT FACE="Courier New, serif"><B>&lt;install
	dir&gt;\rtklib_&lt;ver&gt;/data/*.cmd</B></FONT>.</P>
</OL>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><IMG SRC="manual_html_m2b51d345.png" ALIGN=BOTTOM WIDTH=267 HEIGHT=242 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in">Figure 3.2-5   Serial/TCP
Commands Dialog of RTKNAVI</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<OL START=7>
	<LI><P STYLE="margin-bottom: 0in">A line starting with &quot;!&quot;
	in the commands is treated as a receiver binary command. The
	following commands can be used for u-blox, SkyTraq and NVS
	receivers. Refer the receivers' manuals for details.<BR><BR>
	</P>
</OL>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>!UBX
...</B></FONT> : u-blox LEA-4T/5T/6T command</P>
<P STYLE="margin-left: 0.75in; margin-bottom: 0in"><FONT FACE="Courier New, serif"><SPAN LANG="da-DK"><B>!UBX
CFG-PRT portid res0 res1 mode baudrate inmask outmask flags</B></SPAN></FONT></P>
<P STYLE="margin-left: 0.75in; margin-bottom: 0in"><FONT FACE="Courier New, serif"><SPAN LANG="da-DK"><B>!UBX
CFG-USB vendid prodid res1 res2 power flags vstr pstr serino</B></SPAN></FONT></P>
<P STYLE="margin-left: 0.75in; margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>!UBX
CFG-MSG msgid rate0 rate1 rate2 rate3</B></FONT></P>
<P STYLE="margin-left: 0.75in; margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>!UBX
CFG-NMEA filter version numsv flags</B></FONT></P>
<P STYLE="margin-left: 0.75in; margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>!UBX
CFG-RATE meas nav time</B></FONT></P>
<P STYLE="margin-left: 0.75in; margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>!UBX
CFG-CFG clear_mask save_mask load_mask</B></FONT></P>
<P STYLE="margin-left: 0.75in; margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>!UBX
CFG-TP interval length status time_ref res adelay rdelay udelay</B></FONT></P>
<P STYLE="margin-left: 0.75in; margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>!UBX
CFG-NAV2  ...</B></FONT></P>
<P STYLE="margin-left: 0.75in; margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>!UBX
CFG-DAT maja flat dx dy dz rotx roty rotz scale</B></FONT></P>
<P STYLE="margin-left: 0.75in; margin-bottom: 0in"><FONT FACE="Courier New, serif"><SPAN LANG="da-DK"><B>!UBX
CFG-INF protocolid res0 res1 mask0 mask1 mask2 mask3</B></SPAN></FONT></P>
<P STYLE="margin-left: 0.75in; margin-bottom: 0in"><FONT FACE="Courier New, serif"><SPAN LANG="da-DK"><B>!UBX
CFG-RST navbbr reset res</B></SPAN></FONT></P>
<P STYLE="margin-left: 0.75in; margin-bottom: 0in"><FONT FACE="Courier New, serif"><SPAN LANG="da-DK"><B>!UBX
CFG-RXM gpsmode lpmode</B></SPAN></FONT></P>
<P STYLE="margin-left: 0.75in; margin-bottom: 0in"><FONT FACE="Courier New, serif"><SPAN LANG="da-DK"><B>!UBX
CFG-ANT flags pins</B></SPAN></FONT></P>
<P STYLE="margin-left: 0.75in; margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>!UBX
CFG-FXN flags treacq tacq treacqoff tacqoff ton toff res basetow</B></FONT></P>
<P STYLE="margin-left: 0.75in; margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>!UBX
CFG-SBAS mode usage maxsbas res scanmode</B></FONT></P>
<P STYLE="margin-left: 0.75in; margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>!UBX
CFG-LIC key0 key1 key2 key3 key4 key5</B></FONT></P>
<P STYLE="margin-left: 0.75in; margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>!UBX
CFG-TM intid rate flags</B></FONT></P>
<P STYLE="margin-left: 0.75in; margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>!UBX
CFG-TM2 ch res0 res1 rate flags</B></FONT></P>
<P STYLE="margin-left: 0.75in; margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>!UBX
CFG-TMODE tmode posx posy posz posvar svinmindur svinvarlimit</B></FONT></P>
<P STYLE="margin-left: 0.75in; margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>!UBX
CFG-EKF ...</B></FONT></P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>!STQ
...</B></FONT> : SkyTraq S1315F binary command</P>
<P CLASS="western" STYLE="margin-left: 0.75in; margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>!STQ
RESTART  [arg...] system restart</B></FONT></P>
<P CLASS="western" STYLE="margin-left: 0.75in; margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>!STQ
CFG-SERI [arg...] configure serial port property</B></FONT></P>
<P CLASS="western" STYLE="margin-left: 0.75in; margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>!STQ
CFG-FMT  [arg...] configure output message format</B></FONT></P>
<P CLASS="western" STYLE="margin-left: 0.75in; margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>!STQ
CFG-RATE [arg...] configure binary measurement output rates</B></FONT></P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>!NVS
...</B></FONT> : NVS NV08C binary command</P>
<P CLASS="western" STYLE="margin-left: 0.75in; margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>!NVS
CFG-PVTRATE [arg...] configure PVT rate</B></FONT></P>
<P CLASS="western" STYLE="margin-left: 0.75in; margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>!NVS
CFG-RAWRATE [arg...] configure raw data rate</B></FONT></P>
<P CLASS="western" STYLE="margin-left: 0.75in; margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>!NVS
CFG-SMOOTH configure smooth range</B></FONT></P>
<P CLASS="western" STYLE="margin-left: 0.75in; margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>!NVS
CFG-BINR xx [...] send binary command for NVS</B></FONT></P>
<P CLASS="western" STYLE="margin-left: 0.75in; margin-bottom: 0in">  
                    <FONT FACE="Courier New, serif"><B>(input
hexadecimal series)</B></FONT></P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>!WAIT
time</B></FONT> : wait for time (ms)</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<OL START=8>
	<LI><P STYLE="margin-bottom: 0in">If you select &quot;TCP Client&quot;
	or &quot;TCP Server&quot; as the stream type, you can set the
	options of &quot;TCP server address&quot; (for TCP Client only) and
	the &quot;Port&quot; number with the &quot;TCP Client Options&quot;
	or &quot;TCP Server Options&quot; dialog. If you select &quot;TCP
	Server&quot; as the stream type, multiple TCP client connections are
	allowed.</P>
</OL>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><IMG SRC="manual_html_633560ce.png" ALIGN=BOTTOM WIDTH=267 HEIGHT=146 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in">Figure 3.2-6   TCP Client
Options Dialog of RTKNAVI</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><BR>
</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><IMG SRC="manual_html_m37c02e89.png" ALIGN=BOTTOM WIDTH=267 HEIGHT=146 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in">Figure 3.2-7   TCP Server
Options Dialog of RTKNAVI</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<OL START=9>
	<LI><P STYLE="margin-bottom: 0in">If you select &quot;NTRIP Client&quot;
	as the stream type, you can set the options of &quot;NTRIP Caster
	Host&quot; address, &quot;Port&quot; number, &quot;Mount-point&quot;
	of NTRIP caster, &quot;User-ID&quot; and &quot;Password&quot; with
	the &quot;NTRIP Client Options&quot; dialog. If you keep the &quot;Port&quot;
	field blank, the default port number (2101) of NTRIP is used. Note
	that &quot;User-ID&quot; cannot contain &quot;:&quot;. 
	</P>
</OL>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><IMG SRC="manual_html_ce0f22d.png" ALIGN=BOTTOM WIDTH=267 HEIGHT=146 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in">Figure 3.2-8   NTRIP
Client Options Dialog of RTKNAVI</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<OL START=10>
	<LI><P STYLE="margin-bottom: 0in">If you select &quot;File&quot; as
	the stream type, input the file path to the text field Input File
	Paths. Fill in the path directly or select a file with the file
	selection dialog by pushing  ...  button. The input file should be a
	 receiver raw data log. You can set the replay speed and the start
	time offset of the log file in Time field (To use the feature, you
	have to record the log with the time-tag file.)</P>
</OL>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><IMG SRC="manual_html_792d5107.png" ALIGN=BOTTOM WIDTH=330 HEIGHT=216 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in">Figure 3.2-9   Input
Streams Dialog of RTKNAVI</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<OL START=11>
	<LI><P STYLE="margin-bottom: 0in">By pushing the &quot;Opt&quot;
	button right of the input stream &quot;Format&quot;, you can set
	receiver-dependent options like &quot;<FONT FACE="Courier New, serif"><B>-GL1X
	-RL1C -EPHALL</B></FONT>&quot; with the &quot;Receiver Option&quot;
	dialog. Multiple options can be used separated by spaces. For
	detailed receiver-dependent options, refer Appendix D.4 Receiver
	Dependent Input Options. If the input observation data stream
	contain multiple signals in a frequency, a signal in use for
	solutions is selected by the default signal priorities without such
	options. Refer Appendix D.3 Default Priorities for Multiple Signals.</P>
</OL>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><IMG SRC="manual_html_62f30909.png" ALIGN=BOTTOM WIDTH=190 HEIGHT=77 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in">Figure 3.2-10   Receiver
Option Dialog of RTKNAVI</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><BR>
</P>
<OL START=12>
	<LI><P STYLE="margin-bottom: 0in">In case of using a NRTK (network
	RTK) service, which requires NMEA GPGGA messages to select reference
	station or to setup the VRS (virtual reference station) position,
	select  the message content with the pull down menu at &quot;Transmit
	NMEA GPGGA to Base Station&quot;. If you select &quot;Latitude/Longitude&quot;
	to send a fixed position, fill in the latitude and longitude of the
	position for NMEA GPGGA messages in degree (minus means south or
	west).</P>
</OL>
<P STYLE="margin-bottom: 0in"> 
</P>
<OL START=13>
	<LI><P STYLE="margin-bottom: 0in">For the correction stream, you can
	select &quot;FTP&quot; or &quot;HTTP&quot; as the stream type. After
	pushing &quot;Opt&quot; button, you have to configure FTP or HTTP
	options with the &quot;FTP Option&quot; or &quot;HTTP Option&quot;
	dialog. At first, fill in the server address and the file path in
	the &quot;Download Address&quot; field as the format <FONT FACE="Courier New, serif"><B>&lt;server
	address&gt;/&lt;file path&gt;</B></FONT>. Usually you might need to
	include day or time keywords in <FONT FACE="Courier New, serif"><B>&lt;file
	path&gt;</B></FONT>. For example, in case of downloading IGS
	ultra-rapid ephemeris from the NASA GSFC CDDIS data server , you can
	input the download address
	like:<BR><FONT FACE="Courier New, serif"><B>cddis.gsfc.nasa.gov/gps/products/%W/igu%W%D_%hb.sp3.Z</B></FONT><BR>In
	this case, the keywords <FONT FACE="Courier New, serif"><B>%W</B></FONT>,
	<FONT FACE="Courier New, serif"><B>%D</B></FONT> and <FONT FACE="Courier New, serif"><B>%hb</B></FONT>
	are replaced by GPS week number, day of week and 6 hour of the day
	according to the download time in GPS Time, respectively. For other
	keywords which can be used in the file path, push   ?   button and
	see the dialog. You can also set Download Interval, Download Offset
	(for example, Interval = 6H and Offset = 2 H means the download will
	be tried at 2:00, 8:00, 14:00 and 20:00 in GPS Time), Time Offset in
	Path for replacing the keywords in the file path, Retry Interval,
	User (for FTP only) and Password (for FTP only) for the server. For
	User and Password, &quot;<FONT FACE="Courier New, serif"><B>anonymous</B></FONT>&quot;
	and your mail address are usually used for anonymous FTP servers. 
	</P>
</OL>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><IMG SRC="manual_html_66e20ed1.png" ALIGN=BOTTOM WIDTH=305 HEIGHT=143 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in">Figure 3.2-11   FTP Option
Dialog of RTKNAVI</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><BR>
</P>
<P ALIGN=LEFT STYLE="margin-left: 0.25in; margin-bottom: 0in">To use
download files, you also have to set the file format in the &quot;Input&quot;
dialog. Current version only supports SP3 precise ephemeris for this
purpose. Downloaded files are saved in a local directory. The local
directory path shall be set with the &quot;Options&quot; dialog -
&quot;Files&quot; - &quot;FTP/HTTP Local Directory&quot;.<BR><BR>
</P>
<OL START=14>
	<LI><P STYLE="margin-bottom: 0in">To output of the positioning
	solutions by RTKNAVI, you shall set the output streams. To set the
	output streams, push the button   O   upper right in the main
	window. You can see the &quot;Output Streams&quot; dialog. Check and
	set the stream type of solution in the dialog. You can configure two
	independent output streams as maximum. You can select the stream
	type out of &quot;Serial&quot;, &quot;TCP Client&quot;, &quot;TCP
	Server&quot;, &quot;NTRIP Server&quot; and &quot;File&quot;. The
	options are similar to the input streams. You also have to select
	the following output format options. The time and latitude/longitude
	formats, the type of height and the geoid model and the NMEA
	interval  in output messages also can be configured by the
	positioning options described in 3.5.</P>
</OL>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>(a)
Lat/Lon/Height		: Latitude, longitude and height<BR>(b)
X/Y/Z-ECEF			: X/Y/Z components in ECEF frame<BR>(c)
E/N/U-Baseline		: E/N/U components of the baseline<BR>(d)
NMEA0183			: NMEA0183 GPRMC, GPGGA, GPGSA, GLGSA, GAGSA,<BR> 				 
GPGSV, GLGSV and GAGSV</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><IMG SRC="manual_html_m288e98e3.png" ALIGN=BOTTOM WIDTH=322 HEIGHT=152 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in">Figure 3.2-12   Output
Streams Dialog of RTKNAVI</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<OL START=15>
	<LI><P STYLE="margin-bottom: 0in">If you select &quot;File&quot; as
	the output stream type, you can include some keywords in the file
	path to be replaced by date or time. Push   ?   button to show the
	keyword replacement in the file paths. If you set the &quot;Swap
	Intv&quot; option, the output file is swapped periodically in the
	specified cycle. To use the file swap feature, the file path must
	contain the keywords to be replaced by the swap time in order to
	avoid overwriting the previous file.<BR><BR>
	</P>
</OL>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><IMG SRC="manual_html_f784e3.png" ALIGN=BOTTOM WIDTH=266 HEIGHT=137 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in">Figure 3.2-13   Keyword
Replacement Dialog of RTKNAVI</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><BR>
</P>
<OL START=16>
	<LI><P STYLE="margin-bottom: 0in">If you select &quot;NTRIP Server&quot;
	as the output stream type, you have to set NTRIP server options with
	the &quot;NTRIP Server Option&quot; dialog. The options include the
	address of &quot;NTRIP Caster Host&quot;, the &quot;Port&quot;
	number to connect NTRIP caster, NTRIP &quot;Mount-point&quot;,
	&quot;Password&quot; and &quot;String&quot; showing the source-table
	parameters to NTRIP Caster. If the &quot;Port&quot; field blank, the
	default port number (80) is used. The button   Ntrip...   launches
	the NTRIP browser AP to show the source table provided by the NTRIP
	caster. Refer 3.10 NTRIP Browser for details.</P>
</OL>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
<BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in; page-break-before: always">
<BR>
</P>
<P ALIGN=CENTER STYLE="margin-left: 0.13in; margin-bottom: 0in"><IMG SRC="manual_html_37627cd0.png" ALIGN=BOTTOM WIDTH=267 HEIGHT=146 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in">Figure 3.2-14   NTRIP
Server Options Dialog of RTKNAVI</P>
<P ALIGN=CENTER STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<OL START=17>
	<LI><P STYLE="margin-bottom: 0in">To output an input stream as a
	path-through log, set the log streams. To configure the log streams,
	push the button   L   upper right in the main window. You can see
	the &quot;Log Streams&quot; dialog. The settings  are similar to the
	output streams. If you want to replay the log file as an input
	stream later, you have to check the &quot;Time-Tag&quot; option and
	output the time tag file simultaneously. The output path of the time
	tag file is automatically set to <FONT FACE="Courier New, serif"><B>&lt;output
	file path&gt;.tag</B></FONT>. The keyword replacements in the file
	paths and the swap interval are the same as the &quot;Output
	Streams&quot; dialog.<BR><BR>
	</P>
</OL>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><IMG SRC="manual_html_6b56eb5d.png" ALIGN=BOTTOM WIDTH=322 HEIGHT=184 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in">Figure 3.2-15   Log
Streams Dialog of RTKNAVI</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><BR>
</P>
<OL START=18>
	<LI><P STYLE="margin-bottom: 0in">To configure the positioning
	options, push  Options...  button and set the options in the
	&quot;Options&quot; dialog. For details of the positioning options,
	refer 3.5 Configure Positioning Options for RTKNAVI and RTKPOST.</P>
</OL>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<OL START=19>
	<LI><P STYLE="margin-bottom: 0in">Push   Start   button. The status
	of each streams are shown on the upper right indicators. From the
	left, they show the stream/processing status of Input Rover, Input
	Base Station, Input Correction, the positioning process, Output
	Solution 1, Output Solution 2, Log Rover, Log Base Station and Log
	Correction. <FONT COLOR="#666699">Gray</FONT> represents not used,
	<FONT COLOR="#ff9900">Orange</FONT> means waiting for the
	connection, <FONT COLOR="#006600">Deep-green</FONT> means connected
	or running, <FONT COLOR="#66ff33">Light-green</FONT> means data
	active (input, output or processing) and <FONT COLOR="#ff0000">Red</FONT>
	means a communication error occurs. Some status messages are also
	shown in the lower center message area in the main window. To stop
	the positioning process in RTKNAVI push  Stop  button.</P>
</OL>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><IMG SRC="manual_html_4125a81c.png" ALIGN=BOTTOM WIDTH=310 HEIGHT=228 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in">Figure 3.2-16   Main
Window of RTKNAVI (RUNNING)</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<OL START=20>
	<LI><P STYLE="margin-bottom: 0in"> After the input observation data
	and ephemerides are completed and valid, RTKNAVI computes the
	positioning solution and display it in the solution display left in
	the main window with the solution status (<FONT COLOR="#006600">FIX</FONT>,
	<FONT COLOR="#ff9900">FLOAT</FONT>, <FONT COLOR="#0000cc">DGPS</FONT>,
	<FONT COLOR="#ff00ff">SBAS</FONT>, <FONT COLOR="#ff0000">SINGLE</FONT>
	or <FONT COLOR="#006699">PPP</FONT>), E/N/U or X/Y/Z components of
	the standard deviation, Age (age of differential), Ratio (ratio
	factor of ambiguity validation) and # of Sat (number of valid
	satellites). To switch the format in the solution display, push 
	<IMG SRC="manual_html_m2f9a5f0e.png" ALIGN=BOTTOM WIDTH=16 HEIGHT=16 BORDER=0>
	button upper right corner. You can switch the solution to
	Lat/Lon/Height (degree/minute/second), Lat/Lon/Height (degree),
	X/Y/Z-ECEF (m), E/N/U-Baseline (m), Pitch/Yaw/Length-Baseline (deg,
	m), alternatively. In the Lat/Lon/Height modes, the labels &quot;H&quot;
	and &quot;He&quot; indicates the geodetic and ellipsoidal height,
	respectively.</P>
</OL>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><IMG SRC="manual_html_m13237777.png" ALIGN=BOTTOM WIDTH=109 HEIGHT=79 BORDER=0><IMG SRC="manual_html_md160b47.png" ALIGN=BOTTOM WIDTH=109 HEIGHT=79 BORDER=0><IMG SRC="manual_html_3743b9ff.png" ALIGN=BOTTOM WIDTH=109 HEIGHT=79 BORDER=0><IMG SRC="manual_html_m13ec28f8.png" ALIGN=BOTTOM WIDTH=109 HEIGHT=79 BORDER=0><IMG SRC="manual_html_339f7435.png" ALIGN=BOTTOM WIDTH=109 HEIGHT=79 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in">Figure 3.2-17   Solution
Status Display of RTKNAVI</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><BR>
</P>
<OL START=21>
	<LI><P STYLE="margin-bottom: 0in"> To switch the format in the time
	display, push  GPST  button upper center in the main window. You can
	switch the time system to GPST, UTC, LT (local time) and GPST (GPS
	week/TOW), alternatively.<BR><BR>
	</P>
	<LI><P STYLE="margin-bottom: 0in">In the status display right in the
	main window, observation SNR (signal to noise ratio, C/N0) status or
	visible satellites in skyplot are shown. By pushing 
	<IMG SRC="manual_html_m2f9a5f0e.png" ALIGN=BOTTOM WIDTH=16 HEIGHT=16 BORDER=0>
	button upper right corner of the status display, you can switch the
	contents to Rover : Base SNR, Rover SNR, Rover Skyplot, Base Skyplot
	and Baseline plot,  Wide Rover : Base SNR, Wide-mode Rover SNR,
	alternatively. You can switch the frequency show in the plot by
	pushing the second 
	<IMG SRC="manual_html_m2f9a5f0e.png" ALIGN=BOTTOM WIDTH=16 HEIGHT=16 BORDER=0>
	button near the upper right corner. In the SNR plots or the
	Skyplots, the colors except for <FONT COLOR="#7f7f7f">Gray</FONT> as
	not-in-use indicate the signal SNR as: <FONT COLOR="#006600">&gt; 45
	...</FONT> <FONT COLOR="#ff9900">40 ...</FONT> <FONT COLOR="#ff00ff">35
	...</FONT> <FONT COLOR="#ff00ff">25</FONT><FONT COLOR="#ff0000"> ...</FONT>
	<FONT COLOR="#808080">&lt; 25</FONT> (dBHz). The colors of the
	satellite IDs in the SNR plots also indicate the satellite system
	as: <FONT COLOR="#006600">GPS (G)</FONT>, <FONT COLOR="#cccc00">GLONASS
	(R)</FONT>, <FONT COLOR="#993366">Galileo (E)</FONT>, <FONT COLOR="#0033cc">QZSS
	(J)</FONT>, <FONT COLOR="#993300">BeiDou (C)</FONT> and <FONT COLOR="#777777">SBAS
	(S)</FONT>.</P>
</OL>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><IMG SRC="manual_html_67b6aa02.png" ALIGN=BOTTOM WIDTH=109 HEIGHT=79 BORDER=0><IMG SRC="manual_html_3278997a.png" ALIGN=BOTTOM WIDTH=109 HEIGHT=79 BORDER=0><IMG SRC="manual_html_e312673.png" ALIGN=BOTTOM WIDTH=109 HEIGHT=80 BORDER=0><IMG SRC="manual_html_m631b7000.png" ALIGN=BOTTOM WIDTH=109 HEIGHT=79 BORDER=0><IMG SRC="manual_html_16109b92.png" ALIGN=BOTTOM WIDTH=109 HEIGHT=79 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><IMG SRC="manual_html_2f509a17.png" ALIGN=BOTTOM WIDTH=109 HEIGHT=79 BORDER=0><IMG SRC="manual_html_390a74c.png" ALIGN=BOTTOM WIDTH=109 HEIGHT=79 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in">Figure 3.2-18   Satellite
and Signal Status Display of RTKNAVI</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><BR>
</P>
<OL START=23>
	<LI><P STYLE="margin-bottom: 0in">The size of RTKNAVI window can be
	changed by dragging the edge of the window. The separator between
	the left and the right sub-windows can be also dragged to change the
	layout of the window. To show the status of many of satellites, use
	this feature introduced in ver. 2.4.2. The font in the Solution
	sub-window can be changed by the settings by the options dialog the
	&quot;Options&quot; - &quot;Misc&quot; - &quot;Solution Font&quot;.</P>
</OL>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><IMG SRC="manual_html_mc6a1764.png" ALIGN=BOTTOM WIDTH=566 HEIGHT=227 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in">Figure 3.2-19   Size
Expanded Main Window of RTKNAVI</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<OL START=24>
	<LI><P STYLE="margin-bottom: 0in">By pushing  Plot...  button, you
	can execute RTKPLOT to plot the current position of the rover
	receiver on the graph as the real-time solution mode. For details to
	use RTKPLOT, please refer 3.7 View and Plot Solutions and
	Observation Data with RTKPLOT.</P>
</OL>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><IMG SRC="manual_html_m77af1039.png" ALIGN=BOTTOM WIDTH=451 HEIGHT=381 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in">Figure 3.2-20   RTKPLOT
Window executed by RTKNAVI</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<OL START=25>
	<LI><P STYLE="margin-bottom: 0in">The positioning solutions are
	recorded in the internal buffer simultaneously. You can save the
	internal solution buffer to the file by pushing  ...   below the
	solution display. The size of the solution buffer and the saved
	solution log can be configured with the &quot;Options&quot; dialog.</P>
</OL>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<OL START=26>
	<LI><P STYLE="margin-bottom: 0in">By pushing the 
	<IMG SRC="manual_html_m76d989f1.png" ALIGN=BOTTOM WIDTH=15 HEIGHT=14 BORDER=0>
	button lower left in the main window, you can see the &quot;RTK
	Monitor&quot; window. With the window, you can see the internal
	status of RTKNAVI. You can select the following contents with the
	upper left pull down menu. Multiple &quot;RTK Monitor&quot; windows
	are allowed to be shown at the same time. To close the window, push 
	Close  button.</P>
</OL>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><IMG SRC="manual_html_1e6359f3.png" ALIGN=BOTTOM WIDTH=384 HEIGHT=257 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in">Figure 3.2-21   RTK
Monitor Window of RTKNAVI</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"> (a) RTK		:
General status of the internal positioning process<BR>(b) Obs Data		:
Input observation data. RCV=1 means rover and 2 means
base-station<BR>(c) Nav GPS		: GPS satellite navigation messages<BR>(d)
Nav GLONASS	: GLONASS satellite navigation messages<BR>(e) Nav
Galileo		: Galileo satellite navigation messages<BR>(f) Nav QZSS		:
QZSS satellite navigation messages<BR>(g) Nav BeiDou		: BeiDou
satellite navigation messages<BR>(h) Nav GEO		: GEO/SBAS satellite
navigation messages<BR>(i) Time/Iono		: Time and Ionosphere
parameters<BR>(j) Streams		: Status of input, output and log
streams<BR>(k) Sat GPS		: Status of GPS satellites<BR>(l) Sat
GLONASS	: Status of GLONASS satellites<BR>(m) Sat Galileo		: Status
of Galileo satellites<BR>(n) Sat QZSS		: Status of QZSS
satellites<BR>(o) Sat BeiDou		: Status of BeiDou satellites<BR>(p)
Sat GEO		: Status of GEO/SBAS satellites<BR>(q) States		: State
vector values of the estimation filter<BR>(r) Covariance		:
Covariance matrix of the estimation filter <BR>(s) SBAS Msgs		: HEX
dump of input SBAS messages<BR>(t) SBAS Long		: SBAS long term
satellite corrections<BR>(u) SBAS Iono		: SBAS ionospheric delay
corrections<BR>(v) SBAS Fast		: SBAS fast corrections<BR>(w) RTCM
Msgs		: Status of RTCM 2 or 3 messages<BR>(x) RTCM DGPS		: RTCM DGPS
corrections</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">(y) RTCM SSR		:
RTCM SSR corrections<BR>(z) LEX Msgs		: (reserved)</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">(aa) LEX
Eph/Clock	: (reserved)</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">(ab) LEX Iono		:
(reserved)</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">(ac) Iono
Correction	: Ionosphere corrections</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">(ad) (1) Rover		:
Dump of Input Rover stream<BR>(ae) (2) Base Station	: Dump of Input
Base Station stream<BR>(af) (3) Correction	: Dump of Input Correction
stream<BR>(ag) (4)(5)Solution 1/2	: Dump of Output Solution 1/2
stream<BR>(ah) Error/Warning	: Error or warning messages</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><BR>
</P>
<OL START=27>
	<LI><P STYLE="margin-bottom: 0in">In case of selecting (1) Rover,
	(2) Base Station or (3) Correction for &quot;RTK Monitor&quot;, you
	can select the input message format with the pull-down menu upper
	center of the window and dump the messages in the input stream. A
	dump line shows a message containing the fields: message type,
	(message length in bytes) : message contents depending on the
	message format.</P>
</OL>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><IMG SRC="manual_html_10484326.png" ALIGN=BOTTOM WIDTH=393 HEIGHT=300 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in">Figure 3.2-22   Stream
Dump in RTK Monitor Window of RTKNAVI</P>
<P ALIGN=CENTER STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<OL START=28>
	<LI><P STYLE="margin-bottom: 0in">By pushing  
	<IMG SRC="manual_html_7a1aca9f.png" ALIGN=BOTTOM WIDTH=14 HEIGHT=14 BORDER=0>
	button lower right in the main window, you can minimize the main
	window as an icon in the task-tray of Windows desktop. To restore
	the main window, double-click the task-tray-icon or click
	right-button on the task-tray-icon and select menu &quot;Main
	Window...&quot;.</P>
</OL>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<H2 CLASS="western" STYLE="page-break-before: always"><A NAME="__RefHeading__24383_755379278"></A><A NAME="_Toc352540054"></A><A NAME="_Toc240041966"></A><A NAME="_Toc239994132"></A><A NAME="_Toc239934872"></A><A NAME="_Toc239934759"></A>
3.3	Configure Input, Output and Log Streams for RTKNAVI</H2>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in">For relative positioning like
RTK-GPS/GNSS, the rover receiver and the base station receiver are
usually placed on the separated sites. In other cases, user might use
the positioning result at the remote site far from these receivers.
To interconnect these sites, user has to establish data communication
links. To facilitate easy setup of these communication links, RTKLIB
provides a communication server utility AP STRSVR, with which user
can configure input and output data stream via these communication
links. STRSVR also has the function of relay or split the data stream
for real-time positioning with RTKNAVI.</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in">For example, to receive observation
data of a remote base station at a rover receiver site and to get
RTK-GPS solution, user can place a remote PC installing STRSVR
connecting to the base station receiver and can configure STRSVR to
send data to the rover site. The following examples show the typical
applications of RTKNAVI and SVRSVR.</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<OL>
	<LI><P STYLE="margin-bottom: 0in">Single-point positioning and
	output solutions to a file</P>
</OL>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<OL START=2>
	<LI><P STYLE="margin-bottom: 0in">Single point positioning, output
	solutions to a serial device, log data to a file</P>
</OL>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
<BR>
</P>
<OL START=3>
	<LI><P STYLE="margin-bottom: 0in; page-break-before: always">RTK-GPS/GNSS,
	input the rover and base-station data from two serial devices</P>
</OL>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<OL START=4>
	<LI><P STYLE="margin-bottom: 0in">RTK-GPS/GNSS, input rover data
	from a serial port and input base-station data from a remote
	receiver via Wi-Fi network.</P>
</OL>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<OL START=5>
	<LI><P STYLE="margin-bottom: 0in">RTK-GPS/GNSS, input rover data
	from a serial port and input base station data via mobile phone
	Internet connection</P>
</OL>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
<BR>
</P>
<OL START=6>
	<LI><P STYLE="margin-bottom: 0in; page-break-before: always">RTK-GPS/GNSS,
	input data from a serial port and input base station data via a
	NTRIP caster on Internet. The current version does not support NTRIP
	caster feature. Please employ some alternative NTRIP caster
	implementation.</P>
</OL>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<OL START=7>
	<LI><P STYLE="margin-bottom: 0in">RTK-GPS/GNSS with NRTK (Network
	RTK) service via Internet</P>
</OL>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
<BR>
</P>
<P STYLE="margin-bottom: 0in; page-break-before: always">(8) Multiple
RTK-GPS/GNSS with single NRTK service</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<OL START=9>
	<LI><P STYLE="margin-bottom: 0in">Real-time PPP with real-time
	satellite orbit and clock provided as a NTRIP stream.</P>
</OL>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
<BR>
</P>
<P STYLE="margin-bottom: 0in; page-break-before: always">(10)
Long-baseline RTK with FTP download of precise ephemeris</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in">The following instructions are for the
operation of STRSVR.</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<OL>
	<LI><P STYLE="margin-bottom: 0in">Execute the binary AP file
	<FONT FACE="Courier New, serif"><B>&lt;install
	dir&gt;\rtklib_&lt;ver&gt;\bin\strsvr.exe</B></FONT>. You can see
	the main window of STRSVR.</P>
</OL>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><IMG SRC="manual_html_m260cf75b.png" ALIGN=BOTTOM WIDTH=320 HEIGHT=200 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in">Figure 3.3-1   Main Window
of STRSVR</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<OL START=2>
	<LI><P STYLE="margin-bottom: 0in">To configure the input stream,
	select the stream type with pull down menu at &quot;(0) Input&quot;.
	Selectable stream types are Serial, TCP Client, TCP Server, NTRIP
	Client, File, FTP or HTTP. The stream options or the
	startup/shutdown command can be set as well as Input Streams for
	RTKNAVI.</P>
</OL>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<OL START=3>
	<LI><P STYLE="margin-bottom: 0in">To configure the output streams,
	select the stream type with pull down menu at (1) Output, (2) Output
	or (3) Output. The setting for the output streams are same as Output
	Streams or Log Streams for RTKNAVI.</P>
	<LI><P STYLE="margin-bottom: 0in">In version 2.4.2, the stream
	format conversion function is added. To use the function, push Conv
	button right of the pull down menu of the output stream. You can see
	&quot;Conversion Options&quot; dialog. To enable the stream format
	conversion function, check the upper left checkbox in the dialog and
	select input and output format by the pull down menus. Current
	version supports the following input and output formats.<BR>(a)
	Input:  	RTCM3, RTCM2, NovAtel OEM6, NovAtel OEM3, u-blox, Superstar
	II, Hemisphere,<BR>		 SkyTraq, GW10, Javad, NVS BINR and BINEX <BR>(b)
	Output: 	RTCM 3 (RTCM 2 is not supported yet)</P>
</OL>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><IMG SRC="manual_html_47841ae7.png" ALIGN=BOTTOM WIDTH=300 HEIGHT=118 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in">Figure 3.3-2   Conversion
Option Dialog of STRSVR</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">Output messages
shall be specified in the Message Types field in the dialog as the
form:</P>
<P ALIGN=CENTER STYLE="margin-left: 0.25in; margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>nnnn(ss),
nnnn(ss), nnnn(ss), ....</B></FONT></P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">Specify the
message types as the fields<FONT FACE="Courier New, serif"><B> nnnn</B></FONT>
and the message intervals as the fields <FONT FACE="Courier New, serif"><B>(ss)</B></FONT>
in seconds. The message interval can be omitted. In this case, the
message interval is determined by the input message interval. The
following table shows all of the supported output RTCM messages. For
antenna info messages, the fields are given by the &quot;Options&quot;
dialog. Message input options can also be specified in the &quot;Options&quot;
field. Refer D.5 for the receiver dependent options for details.</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P ALIGN=CENTER STYLE="margin-left: 0.25in; margin-bottom: 0in">Supported
output RTCM 3 message type</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">      
<FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>----------------------------------------------------------------------</B></FONT></FONT></P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">          <FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>TYPE
      GPS     GLONASS   Galileo    QZSS     BeiDou     SBAS</B></FONT></FONT></P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">      
<FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>----------------------------------------------------------------------</B></FONT></FONT></P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">        <FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>OBS
C-L1  : 1001      1009        -         -         -         -</B></FONT></FONT></P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">            <FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>F-L1
 : 1002      1010        -         -         -         -</B></FONT></FONT></P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">            <FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>C-L12
: 1003      1011        -         -         -         -</B></FONT></FONT></P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">            <FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>F-L12
: 1004      1012        -         -         -         -</B></FONT></FONT></P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">        <FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>NAV
      : 1019      1020      1045*     1044*       -         -</B></FONT></FONT></P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">                  
   <FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>-
        -       1046*       -         -         -</B></FONT></FONT></P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">        <FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>MSM
1     : 1071      1081      1091      1111*     1121*     1101*</B></FONT></FONT></P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">            <FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>2
    : 1072      1082      1092      1112*     1122*     1102*</B></FONT></FONT></P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">            <FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>3
    : 1073      1083      1093      1113*     1123*     1103*</B></FONT></FONT></P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">            <FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>4
    : 1074      1084      1094      1114*     1124*     1104*</B></FONT></FONT></P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">            <FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>5
    : 1075      1085      1095      1115*     1125*     1105*</B></FONT></FONT></P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">            <FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>6
    : 1076      1086      1096      1116*     1126*     1106*</B></FONT></FONT></P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">            <FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>7
    : 1077      1087      1097      1117*     1127*     1107*</B></FONT></FONT></P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">        <FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>ANT
INFO  : 1005 1006 1007 1008 1033</B></FONT></FONT></P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">      
<FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>----------------------------------------------------------------------</B></FONT></FONT></P>
<P ALIGN=CENTER STYLE="margin-left: 0.25in; margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>*
draft version of RTCM 3 messages</B></FONT></FONT></P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<OL START=5>
	<LI><P STYLE="margin-bottom: 0in">Push  Start  button in the main
	window. The communication status is shown in the message area lower
	center of the main window. Status indicators left side of the main
	window also shows the communication status. The indicator colors
	means: <FONT COLOR="#ff9900">Orange</FONT>: waiting connection,
	<FONT COLOR="#006600">Dark-Green</FONT>: connected, <FONT COLOR="#66ff33">Light-Green</FONT>:
	data active, <FONT COLOR="#ff0000">Red</FONT>: error. Total data
	amount (bytes) and data rate (bps) of the input and output streams
	are also shown in right side. To stop the communication, push  Stop 
	button.</P>
</OL>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<OL START=6>
	<LI><P STYLE="margin-bottom: 0in">By pushing  Options...  button,
	you can set the communication options with the &quot;Options&quot;
	dialog. To send NMEA GPGGA message to the server connected the input
	stream, check &quot;NMEA Request Cycle&quot; and set the request
	cycle (ms) and latitude/longitude in the messages. To connect an
	external NTRIP caster from the inside of the firewall via a
	HTTP-proxy server, you can input the address and the port number as
	the form <FONT FACE="Courier New, serif"><B>&lt;address&gt;:&lt;port&gt;
	</B></FONT>in the &quot;HTTP/NTRIP Proxy&quot; field. The other
	fields in the dialog are for antenna and station information
	messages to be generated in case of using the format conversion
	feature and sending antenna information messages.</P>
</OL>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><IMG SRC="manual_html_a4ffe02.png" ALIGN=BOTTOM WIDTH=316 HEIGHT=252 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in">Figure 3.3-3   Options
Dialog of STRSVR</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in; page-break-before: always"><A NAME="_Toc352540055"></A><A NAME="_Toc240041967"></A><A NAME="_Toc239994133"></A><A NAME="_Toc239934873"></A><A NAME="_Toc239934760"></A>
<FONT FACE="Lucida Sans Unicode, serif"><FONT SIZE=3><SPAN LANG="en-US">3.4	Post-Processing
Analysis with RTKPOST</SPAN></FONT></FONT></P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in">RTKLIB contains a post processing
analysis AP RTKPOST. RTKPOST inputs the standard RINEX 2.10, 2.11,
2.12, 3.00, 3.01, 3.02 (draft) observation data and navigation
message files (GPS, GLONASS, Galileo, QZSS, BeiDou and SBAS) and can
computes the positioning solutions by various positioning modes
including Single-point, DGPS/DGNSS, Kinematic, Static, PPP-Kinematic
and PPP-Static.</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<OL>
	<LI><P STYLE="margin-bottom: 0in">Execute the binary AP file
	<FONT FACE="Courier New, serif"><B>&lt;install
	dir&gt;\rtklib_&lt;ver&gt;\bin\rtkpost.exe</B></FONT>. You can see
	the main window of RTKPOST. You can execute the binary AP file
	<FONT FACE="Courier New, serif"><B>&lt;install
	dir&gt;\rtklib_&lt;ver&gt;\bin\rtkpost_mkl.exe</B></FONT><FONT FACE="Courier New, serif">
	</FONT>instead, which is a version of RTKPOST linking the Intel MKL
	library for fast matrix computation.</P>
</OL>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><IMG SRC="manual_html_425e02ae.png" ALIGN=BOTTOM WIDTH=368 HEIGHT=284 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in">Figure 3.4-1   Main Window
of RTKPOST</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<OL START=2>
	<LI><P STYLE="margin-bottom: 0in">Input the RINEX observation data
	file path of the rover receiver in the text field &quot;RINEX OBS(:
	Rover)&quot;. Fill in the file path or select a file using the file
	selection dialog shown by pushing  ...  button. You can use the
	compressed file by GZIP <SUP>[57]</SUP> (<FONT FACE="Courier New, serif"><B>.gz</B></FONT>),
	COMPRESS (<FONT FACE="Courier New, serif"><B>.z</B></FONT>) or
	Hatanaka-Compression <SUP>[58]</SUP> (<FONT FACE="Courier New, serif"><B>.yyd</B></FONT>)
	for the RINEX observation data. If the compression file or not is
	recognized by the file extension. If a wild-card (<FONT FACE="Courier New, serif"><B>*</B></FONT>)
	is included in the file path,  the wild-card is expanded and the
	multiple files are read.</P>
</OL>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<OL START=3>
	<LI><P STYLE="margin-bottom: 0in">If you process RINEX data in the
	relative positioning modes as: DGPS/DGNSS, Kinematic, Static, 
	Moving-Base or Fixed, you have to input the second file path of the
	base-station receiver in the &quot;RINEX OBS: Base Station&quot;
	field in addition to the rover observation data file.</P>
</OL>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<OL START=4>
	<LI><P STYLE="margin-bottom: 0in">You also have to input the path of
	RINEX navigation message files of GPS, GLONASS, Galileo, QZSS and
	SBAS in the &quot;RINEX *NAV/CLK, SP3, IONEX or SBS/ EMS&quot;
	field. If you leave first and second field blank, the observation
	data file path with the extension replaced by <FONT FACE="Courier New, serif"><B>.*nav
	</B></FONT>(<FONT FACE="Courier New, serif"><B>.obs</B></FONT>) or
	<FONT FACE="Courier New, serif"><B>.yyN,.yyG,.yyH,.yyQ</B></FONT>
	and <FONT FACE="Courier New, serif"><B>.yyP </B></FONT>(<FONT FACE="Courier New, serif"><B>.yyO</B></FONT>)
	is used for the navigation message files of GPS, GLONASS, Galileo,
	QZSS, BeiDou and SBAS. If a wild-card (<FONT FACE="Courier New, serif"><B>*</B></FONT>)
	is included in the file path,  the wild-card is expanded and the
	multiple files are used like observation data files. To use precise
	ephemeris and clock for PPP-Kinematic, PPP-Static or PPP-Fixed mode,
	you can input a SP3-c (for precise satellite ephemeris and clock) or
	RINEX CLK (for precise satellite clock) file path in the field. You
	can input an IONEX 1.0 file path for ionospheric VTEC grid
	corrections. For SBAS corrections, you can input a SBAS message log
	file path as RTKLIB format or EMS (EGNOS message server) 2.0 format
	file. You can also include wild-cards (<FONT FACE="Courier New, serif"><B>*</B></FONT>)
	in these file paths. The wild-cards are expanded and multiple files
	are used. You can input SSR (state space representation) corrections
	as RTCM 3 messages in a input file field. The formats of these input
	files are recognized by their extensions as follows:</P>
</OL>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>(a)
<FONT FACE="Courier New, serif"><B>.sp3,.SP3,.eph,.EPH</B></FONT>	:
SP3-c precise ephemeris file <SUP>[22]</SUP><BR>(b)
<FONT FACE="Courier New, serif"><B>.sbs,.SBS,.ems,.EMS</B></FONT>	:
SBAS message log file (Appendix B.2 and <SUP>[26]</SUP>)<BR>(c)
<FONT FACE="Courier New, serif"><B>.rtcm3,.RTCM3</B></FONT>		: RTCM 3
SSR correction message file <SUP>[18]</SUP><BR>(d) <FONT FACE="Courier New, serif"><B>.*i,.*I</B></FONT>			:
IONEX VTEC grid data file <SUP>[24]</SUP><BR>(e) <FONT FACE="Courier New, serif"><B>others</B></FONT>			:
RINEX OBS, NAV or CLK (automatically recognized) <SUP>[9]-[15]</SUP></P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<OL START=5>
	<LI><P STYLE="margin-bottom: 0in">Input the output file path in the
	text field &quot;Solution&quot;. The field is automatically set as
	the first input file path with the extension replaced by <FONT FACE="Courier New, serif"><B>.pos</B></FONT>
	or <FONT FACE="Courier New, serif"><B>.nmea</B></FONT>. If you check
	&quot;Dir&quot; and fill in the field, the output directory is set
	to the specified directory. You can modify the output file path
	manually by editing the field content.</P>
</OL>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<OL START=6>
	<LI><P STYLE="margin-bottom: 0in">Push  Options...  button to set
	the processing options. For the detailed options for RTKPOST, refer
	3.5 Configure Positioning Options for RTKNAVI and RTKPOST. You can
	set the start time or end time by checking and setting Time Start
	(GPST) or Time End (GPST) field in the main window. You also set the
	time interval by checking and setting the &quot;Interval&quot;
	field. With the  ?  button, the input time in GPS time can be
	converted to UTC, GPS Week/TOW, Day of Year, Day of Week, Time of
	Day and Leap Seconds. 
	</P>
</OL>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><IMG SRC="manual_html_m5af2061e.png" ALIGN=BOTTOM WIDTH=149 HEIGHT=145 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in">Figure 3.4-2   Time Dialog
of RTKPOST</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><BR>
</P>
<OL START=7>
	<LI><P STYLE="margin-bottom: 0in">If you check both of the &quot;Time
	Start&quot; and &quot;Time End&quot; fields, you can check &quot;Unit&quot;
	for multiple session analysis. If the &quot;Unit&quot; field checked
	and set the &quot;Unit&quot; time in hours, the analysis session is
	separated to multiple sessions for the unit time. To avoid
	overwriting the previous output file, the output file path has to
	contain the keyword replaced according to the session time.  For the
	details of the keyword replacement in the input or output file
	paths, refer 3.5 Configure Positioning Options for RTKNAVI and
	RTKPOST.</P>
</OL>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<OL START=8>
	<LI><P STYLE="margin-bottom: 0in">Push  Execute   button to start
	the analysis.  The processing status is shown in the status message
	field lower center in the main window. When you see &quot;<FONT FACE="Courier New, serif"><B>done</B></FONT>&quot;
	message here, the analysis is completed. If you want to stop the
	processing on the way, push  Abort  button.<BR><BR>
	</P>
	<LI><P STYLE="margin-bottom: 0in">After completing the analysis, by
	pushing  View...  button, you can display the content of the output
	file by &quot;Text Viewer&quot;. You can reload the output file by
	pushing  
	<IMG SRC="manual_html_m8b38a08.png" ALIGN=BOTTOM WIDTH=15 HEIGHT=15 BORDER=0>
	button in the &quot;Text Viewer&quot; window. To close the window,
	push  Close  button. You can configure &quot;Text Viewer&quot;
	options by pushing  Options...  button. You can also search strings
	in the text by using  Find  button.</P>
</OL>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><BR>
</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><IMG SRC="manual_html_m12511d29.png" ALIGN=BOTTOM WIDTH=448 HEIGHT=317 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in">Figure 3.4-3   Text Viewer
showing Solutions by RTKPOST</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><BR>
</P>
<OL START=10>
	<LI><P STYLE="margin-bottom: 0in">By pushing  Plot...  button, you
	can also plot the result with RTKPLOT. Refer 3.7 View and Plot
	Solutions and Observation Data with RTKPLOT for details.</P>
</OL>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><IMG SRC="manual_html_m67a54eaa.png" ALIGN=BOTTOM WIDTH=451 HEIGHT=381 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in">Figure 3.4-4   RTKPLOT
Window executed by RTKPOST</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><BR>
</P>
<OL START=11>
	<LI><P STYLE="margin-bottom: 0in">By pushing  To KML...  button, the
	output file can be converted to Google Earth KML file with the
	&quot;Google Earth Converter&quot; dialog. Set or select the options
	and push  Convert  button in the dialog. You can launch Google Earth
	with the generated KML/KMZ file by pushing  Google Earth  button. To
	specify the Google Earth execution file, configure &quot;Options&quot;
	- &quot;Files&quot; - &quot;Google Earth Exe File&quot;.</P>
</OL>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><IMG SRC="manual_html_66ddd63b.png" ALIGN=BOTTOM WIDTH=310 HEIGHT=239 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in">Figure 3.4-5   Google
Earth Converter Dialog of RTKPOST</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><BR>
</P>
<OL START=12>
	<LI><P STYLE="margin-bottom: 0in">With  
	<IMG SRC="manual_html_626abcaf.png" ALIGN=BOTTOM WIDTH=15 HEIGHT=15 BORDER=0>
	button in the main window, you can view and plot the input
	observation data RTKPLOT. You can also display the contents of the
	input files with Text Viewer by pushing 
	<IMG SRC="manual_html_7c708dac.png" ALIGN=BOTTOM WIDTH=15 HEIGHT=15 BORDER=0>
	button.</P>
</OL>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<OL START=13>
	<LI><P STYLE="margin-bottom: 0in">In case of output solution
	statistics or debug trace as the processing options, push 
	<IMG SRC="manual_html_7c708dac.png" ALIGN=BOTTOM WIDTH=15 HEIGHT=15 BORDER=0>
	buttons lower left of the window to view the solution statistics
	file or the debug trace file. To check processing error or warning
	in case of improper results, set Debug Trace in &quot;Options&quot;
	- &quot;Output&quot; dialog to &quot;Level 2&quot; (trace ERROR and
	WARNING) and see the output debug trace file.</P>
</OL>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<H2 CLASS="western" STYLE="page-break-before: always"><A NAME="__RefHeading__24385_755379278"></A><A NAME="_Toc239994134"></A><A NAME="_Toc239934874"></A><A NAME="_Toc239934761"></A><A NAME="_Toc352540056"></A><A NAME="_Toc240041968"></A><A NAME="_Toc239994135"></A><A NAME="_Toc239934875"></A><A NAME="_Toc239934762"></A>
3.5	Configure Positioning Options for RTKNAVI and RTKPOST</H2>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in">By pushing  Options...  button in the
main windows of RTKNAVI or RTKPOST, you can set the positioning
options. Selectable or changeable positioning options are as follows.
These options can be saved to the configuration file by pushing    
Save   button on the dialog and select the file path. The options can
be loaded from a configuration file by pushing    Load   button and
selecting a configuration file. For the configuration file, refer
B.4. The keywords which can be included the configuration file are
also shown in the following tables. The models specified in these
options are also explained in Appendix E for details.</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<OL>
	<LI><P STYLE="margin-bottom: 0in">Setting 1</P>
</OL>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><IMG SRC="manual_html_423e82c4.png" ALIGN=BOTTOM WIDTH=318 HEIGHT=258 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in">Figure 3.5-1   Options
Dialog (Setting 1) of RTKNAVI and RTKPOST</P>
<P CLASS="western" ALIGN=CENTER STYLE="margin-bottom: 0in"><BR>
</P>
<TABLE WIDTH=582 BORDER=1 BORDERCOLOR="#00000a" CELLPADDING=7 CELLSPACING=1 FRAME=HSIDES RULES=ROWS>
	<COL WIDTH=75>
	<COL WIDTH=285>
	<COL WIDTH=81>
	<COL WIDTH=80>
	<THEAD>
		<TR>
			<TD WIDTH=75 HEIGHT=7>
				<P CLASS="western" ALIGN=CENTER>Item</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=CENTER>Descriptions</P>
			</TD>
			<TD WIDTH=81>
				<P CLASS="western" ALIGN=CENTER>Configuration File</P>
			</TD>
			<TD WIDTH=80>
				<P CLASS="western" ALIGN=CENTER>Notes</P>
			</TD>
		</TR>
	</THEAD>
	<TBODY>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT>Positioning Mode</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">Set
				positioning mode</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">- Single
				: Single point positioning or SBAS DGPS</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">-
				DGPS/DGNSS : Code-based differential GPS</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">- Static
				: Carrier-based Static positioning</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">-
				Kinematic:  Carrier-based Kinematic positioning</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">-
				Moving-Base: Moving baseline</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">- Fixed:
				Rover receiver position is fixed *</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">- PPP
				Kinematic: Precise Point Positioning with</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"> 
				kinematic mode</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">- PPP
				Static: Precise Point Positioning with static mode</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">- PPP
				Fixed: Rover receiver position is fixed with PPP</P>
				<P CLASS="western" ALIGN=LEFT>  mode *</P>
			</TD>
			<TD WIDTH=81>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>pos1-</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT><FONT FACE="Courier New, serif"><B>posmode</B></FONT></P>
			</TD>
			<TD WIDTH=80>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">*  
				</P>
				<P CLASS="western" ALIGN=LEFT>For residuals analysis</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT>Frequencies</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">Set used
				carrier frequencies</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">- L1 :
				L1 Single frequency</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">- L1+2 :
				L1 and L2 Dual-frequency</P>
				<P CLASS="western" ALIGN=LEFT>- L1+2+5: L1, L2 and L5
				Triple-frequency</P>
			</TD>
			<TD WIDTH=81>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>pos1-</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT><FONT FACE="Courier New, serif"><B>frequency</B></FONT></P>
			</TD>
			<TD WIDTH=80>
				<P CLASS="western" ALIGN=LEFT>N/A to Single, PPP-* modes</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT>Filter Type</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">Set
				filter type</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">-
				Forward: Forward filter solution</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">-
				Backward: Backward filter solution *</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">-
				Combined: Smoother combined solution with</P>
				<P CLASS="western" ALIGN=LEFT>  forward and backward filter
				solutions *</P>
			</TD>
			<TD WIDTH=81>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>pos1-</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT><FONT FACE="Courier New, serif"><B>soltype</B></FONT></P>
			</TD>
			<TD WIDTH=80>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">* 
				</P>
				<P CLASS="western" ALIGN=LEFT>N/A to RTKNAVI and Single mode</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT>Elevation Mask</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><SPAN LANG="da-DK">Set
				elevation mask angle in degree.</SPAN></P>
				<P LANG="da-DK" CLASS="western" ALIGN=LEFT><BR>
				</P>
			</TD>
			<TD WIDTH=81>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><SPAN LANG="da-DK"><B>pos1-</B></SPAN></FONT></P>
				<P CLASS="western" ALIGN=LEFT><FONT FACE="Courier New, serif"><SPAN LANG="da-DK"><B>elmask</B></SPAN></FONT></P>
			</TD>
			<TD WIDTH=80>
				<P LANG="da-DK" CLASS="western" ALIGN=LEFT><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT>SNR Mask</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT>Set SNR mask. Push ... button to
				show the &quot;SNR Mask&quot; dialog. Set SNR thresholds to
				reject satellite signals for each 5 deg elevation bins in the
				dialog. If both of &quot;Rover&quot; and &quot;Base Station&quot;
				are unchecked, these SNR masks are not applied.</P>
			</TD>
			<TD WIDTH=81>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>pos1-</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>snrmask_r,</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT><FONT FACE="Courier New, serif"><B>snrmask_b,
				snrmask_L1, snrmask_L2, snrmask_L5</B></FONT></P>
			</TD>
			<TD WIDTH=80>
				<P CLASS="western" ALIGN=LEFT><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT>Rec Dynamics</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">Set the
				dynamics model of the rover receiver.</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">- OFF:
				Dynamics is not used</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">- ON:
				Receiver velocity and acceleration are</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"> 
				estimated.</P>
				<P CLASS="western" ALIGN=LEFT>The receiver position is predicted
				with the estimated velocity and acceleration. 
				</P>
			</TD>
			<TD WIDTH=81>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>pos1-</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT><FONT FACE="Courier New, serif"><B>dynamics</B></FONT></P>
			</TD>
			<TD WIDTH=80>
				<P CLASS="western" ALIGN=LEFT>Only applicable to DGPS/DGNSS or
				Kinematic modes</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">Earth
				Tides</P>
				<P CLASS="western" ALIGN=LEFT>Correction</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">Set
				whether earth tides correction is applied or not</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">- OFF:
				Not apply earth tides correction</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">- Solid:
				Apply solid earth tides correction</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">-
				Solid/OTL: Apply solid earth tides, OTL (ocean tide</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"> 
				loading) and pole tide corrections. *</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><BR>
				</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">To apply
				OTL correction, set the OTL coefficients file path in &quot;Ocean
				Loading BLQ Format&quot; in the &quot;Files&quot; tab and the
				marker name have to be include in the input RINEX file to select
				the station in BLQ file.</P>
				<P CLASS="western" ALIGN=LEFT>To apply pole tide, set ERP (earth
				rotation parameter) file path in &quot;EOP Data File&quot; in the
				&quot;Files&quot; tab. 
				</P>
			</TD>
			<TD WIDTH=81>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>pos1-</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT><FONT FACE="Courier New, serif"><B>tidecorr</B></FONT></P>
			</TD>
			<TD WIDTH=80>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">N/A to
				Single mode</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">* 
				</P>
				<P CLASS="western" ALIGN=LEFT>N/A to RTKNAVI</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT>Ionosphere Correction</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">Set
				ionospheric correction options. If you set the parameter
				Estimated. Vertical ionospheric delay for each satellite) are
				estimated. For long baseline analysis, ionosphere estimation is
				effective to suppress ionosphere delay effects.</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">- OFF :
				Not apply ionospheric correction</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">-
				Broadcast: Apply broadcast ionospheric model</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">- SBAS:
				Apply SBAS ionospheric model</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">-
				Iono-Free LC: Ionosphere-free linear combination</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">  with
				dual frequency (L1-L2 for GPS/ GLONASS/</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">  QZSS
				or L1-L5 for Galileo) measurements is used for</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"> 
				ionospheric correction</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">-
				Estimate STEC :  Estimate ionospheric parameter</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">  STEC
				(slant total electron content) *</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">- IONEX
				TEC: Use IONEX TEC grid data</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">- QZSS
				Broadcast: Apply broadcast ionosphere model</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"> 
				provided by QZSS</P>
				<P CLASS="western" ALIGN=LEFT>- QZSS LEX: (reserved)</P>
			</TD>
			<TD WIDTH=81>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>pos1-</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT><FONT FACE="Courier New, serif"><B>ionoopt</B></FONT></P>
			</TD>
			<TD WIDTH=80>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">* 
				</P>
				<P CLASS="western" ALIGN=LEFT>N/A to Single, PPP-* modes</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT>Troposphere Correction</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">Set
				whether tropospheric parameters (zenith total delay</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">at rover
				and base-station positions) are estimated or not.</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">- OFF :
				Not apply troposphere correction</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">-
				Saastamoinen: Apply Saastamoinen model</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">- SBAS:
				Apply SBAS tropospheric model (MOPS)</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">-
				Estimate ZTD: Estimate ZTD (zenith total delay)</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"> 
				parameters as EKF states *</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">-
				Estimate ZTD+Grad: Estimate ZTD and horizontal</P>
				<P CLASS="western" ALIGN=LEFT>  gradient parameters as EKF states
				*</P>
			</TD>
			<TD WIDTH=81>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>pos1-</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT><FONT FACE="Courier New, serif"><B>tropopt</B></FONT></P>
			</TD>
			<TD WIDTH=80>
				<P CLASS="western" ALIGN=LEFT>* N/A to Single mode.</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">Satellite
				Ephemeris/</P>
				<P CLASS="western" ALIGN=LEFT>Clock</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">Set the
				type of satellite ephemeris.</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">-
				Broadcast : Use broadcast ephemeris</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">-
				Precise : Use precise ephemeris *</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">-
				Broadcast+SBAS: Broadcast ephemeris with SBAS</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"> 
				long-term and fast correction</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">-
				Broadcast+SSR APC: Broadcast ephemeris with RTCM</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">  SSR
				correction (antenna phase center value)</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">-
				Broadcast+SSR CoM: Broadcast ephemeris with RTCM</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">  SSR
				correction (satellite center of mass value)</P>
				<P CLASS="western" ALIGN=LEFT>- QZSS LEX: (reserved)</P>
			</TD>
			<TD WIDTH=81>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>pos1-</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT><FONT FACE="Courier New, serif"><B>sateph</B></FONT></P>
			</TD>
			<TD WIDTH=80>
				<P CLASS="western" ALIGN=LEFT><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT>Sat PCV</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT>Set whether the satellite antenna
				PCV (phase center variation) model is used or not. To use the
				feature, set &quot;Satellite Antenna PCV File&quot; in &quot;Files&quot;
				tab. 
				</P>
			</TD>
			<TD WIDTH=81>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>pos1-</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT><FONT FACE="Courier New, serif"><B>posopt1</B></FONT></P>
			</TD>
			<TD WIDTH=80>
				<P CLASS="western" ALIGN=LEFT>N/A to Single mode</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT>Rec PCV</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT>Set whether the receiver antenna
				PCV model is used or not. To use the feature, set &quot;Receiver
				Antenna PCV File&quot; in &quot;Files&quot; tab. 
				</P>
			</TD>
			<TD WIDTH=81>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>pos1-</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT><FONT FACE="Courier New, serif"><B>posopt2</B></FONT></P>
			</TD>
			<TD WIDTH=80>
				<P CLASS="western" ALIGN=LEFT>N/A to Single mode</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT>PhWindup</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT>Set whether the phase windup
				correction for PPP modes is applied or not. 
				</P>
			</TD>
			<TD WIDTH=81>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>pos1-</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT><FONT FACE="Courier New, serif"><B>posopt3</B></FONT></P>
			</TD>
			<TD WIDTH=80>
				<P CLASS="western" ALIGN=LEFT>Only applicable to PPP-*  modes.</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT>Reject Ecl</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT>Set whether the GPS Block IIA
				satellites in eclipse are excluded or not. The eclipsing Block
				IIA satellites often degrade the PPP solutions due to unpredicted
				behavior of yaw-attitude.</P>
			</TD>
			<TD WIDTH=81>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>pos1-</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT><FONT FACE="Courier New, serif"><B>posopt4</B></FONT></P>
			</TD>
			<TD WIDTH=80>
				<P CLASS="western" ALIGN=LEFT>Only applicable to PPP-*  modes.</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT>RAIM FDE</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT>Set whether RAIM (receiver
				autonomous integrity monitoring) FDE (fault detection and
				exclusion) feature is enabled or not. In case of RAIM FDE
				enabled, a satellite is excluded if SSE (sum of squared errors)
				of residuals is over a threshold. The excluded satellite is
				selected to indicate the minimum SSE.</P>
			</TD>
			<TD WIDTH=81>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>pos1-</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT><FONT FACE="Courier New, serif"><B>posopt5</B></FONT></P>
			</TD>
			<TD WIDTH=80>
				<P CLASS="western" ALIGN=LEFT><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT>Excluded Satellites (+PRN:
				Included)</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">Set the
				excluded satellites for positioning. Fill in the PRN numbers of
				the satellites separated by spaces. For GLONASS, Galileo, QZSS,
				BeiDou and SBAS, use Rnn, Enn, Jnn, Cnn and Snn, respectively
				(nn: satellite PRN or slot number).</P>
				<P CLASS="western" ALIGN=LEFT>If &quot;+&quot; is added to the
				head of the satellite ID, the satellite is included for
				positioning even if the satellite is unhealthy.</P>
			</TD>
			<TD WIDTH=81>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>pos1-</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT><FONT FACE="Courier New, serif"><B>exclsats</B></FONT></P>
			</TD>
			<TD WIDTH=80>
				<P CLASS="western" ALIGN=LEFT><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT>Navigation System</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">Check
				used navigation satellite systems. If unchecked, satellites of
				the system are not used for positioning.</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">- GPS</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">-
				GLONASS</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">-
				Galileo</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">- QZSS</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">- SBAS</P>
				<P CLASS="western" ALIGN=LEFT>- BeiDou</P>
			</TD>
			<TD WIDTH=81>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>pos1-</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT><FONT FACE="Courier New, serif"><B>navsys</B></FONT></P>
			</TD>
			<TD WIDTH=80>
				<P CLASS="western" ALIGN=LEFT><BR>
				</P>
			</TD>
		</TR>
	</TBODY>
</TABLE>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><IMG SRC="manual_html_m453937b3.png" ALIGN=BOTTOM WIDTH=308 HEIGHT=143 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in">Figure 3.5-2   SNR Mask
Dialog of RTKNAVI and RTKPOST Options</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<OL START=2>
	<LI><P STYLE="margin-bottom: 0in">Setting 2</P>
</OL>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><BR>
</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><IMG SRC="manual_html_m4f2fa7be.png" ALIGN=BOTTOM WIDTH=318 HEIGHT=258 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in">Figure 3.5-2   Options
Dialog (Setting 2) of RTKNAVI and RTKPOST</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><BR>
</P>
<TABLE WIDTH=582 BORDER=1 BORDERCOLOR="#00000a" CELLPADDING=7 CELLSPACING=1 FRAME=HSIDES RULES=ROWS STYLE="page-break-before: always">
	<COL WIDTH=75>
	<COL WIDTH=285>
	<COL WIDTH=75>
	<COL WIDTH=86>
	<THEAD>
		<TR>
			<TD WIDTH=75 HEIGHT=7>
				<P CLASS="western" ALIGN=CENTER>Item</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=CENTER>Descriptions</P>
			</TD>
			<TD WIDTH=75 VALIGN=TOP>
				<P CLASS="western" ALIGN=CENTER>Configuration File</P>
			</TD>
			<TD WIDTH=86>
				<P CLASS="western" ALIGN=CENTER>Notes</P>
			</TD>
		</TR>
	</THEAD>
	<TBODY>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT>Integer Ambiguity Resolution (GPS)</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">Set the
				strategy of integer ambiguity resolution for GPS</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">- OFF :
				No ambiguity resolution</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">-
				Continuous : Continuously static integer ambiguities</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">  are
				estimated and resolved *</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">-
				Instantaneous : Integer ambiguity is estimated and</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"> 
				resolved by epoch-by-epoch basis *</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">- Fix
				and Hold : Continuously static integer</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"> 
				ambiguities are estimated and resolved. If the</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"> 
				validation OK, the ambiguities are tightly</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"> 
				constrained to the resolved values. *</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">- PPP-AR
				: Ambiguity resolution in PPP</P>
				<P CLASS="western" ALIGN=LEFT>  (Experimental) **</P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>pos2-</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT><FONT FACE="Courier New, serif"><B>armode</B></FONT></P>
			</TD>
			<TD WIDTH=86>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">Default:</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">Continuous
				Not applicable to Single mode.</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">* Only
				applicable to Kinematic, Static, Moving- baseline and Fixed
				modes.</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">** Only
				applicable 
				</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">to PPP-*
				modes</P>
				<P CLASS="western" ALIGN=LEFT>and RTKPOST</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT>Integer Ambiguity Resolution (GLO)</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">Set the
				strategy of GLONASS integer ambiguity resolution</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">- OFF:
				Ambiguities are not fixed.</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">- ON:
				Ambiguities are fixed. Usually the ambiguity of</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">  only
				the same types receiver pair for the rover and</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">  the
				base station can be fixed. The different receiver</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">  types
				have IFB (inter-frequency bias) which cannot</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">  be
				canceled by DD.</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">- Auto
				calibration: Receiver inter-channel bias terms</P>
				<P CLASS="western" ALIGN=LEFT>  are estimated as a linear
				equation by the frequencies.</P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>pos2-</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT><FONT FACE="Courier New, serif"><B>gloarmode</B></FONT></P>
			</TD>
			<TD WIDTH=86>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">Default:</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">ON</P>
				<P CLASS="western" ALIGN=LEFT>Only applicable to Kinematic,
				Static, Moving- baseline and Fixed modes.</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT>Min Ratio to Fix Ambiguity</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT>Set the integer ambiguity
				validation threshold for &quot;ratio-test&quot;, which uses the
				ratio of squared residuals of the best integer vector to the
				second-best vector.</P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>pos2-</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT><FONT FACE="Courier New, serif"><B>arthres</B></FONT></P>
			</TD>
			<TD WIDTH=86>
				<P CLASS="western" ALIGN=LEFT>Default value: 3.0</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT>Min Confidence to Fix Amb.</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT>Set minimum confidence level to fix
				ambiguity in PPP-AR mode</P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT><BR>
				</P>
			</TD>
			<TD WIDTH=86>
				<P CLASS="western" ALIGN=LEFT><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT>Max FCB to Fix Amb.</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT>Set maximum FCB (fractional cycle
				bias) to fix ambiguity in PPP-AR mode</P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT><BR>
				</P>
			</TD>
			<TD WIDTH=86>
				<P CLASS="western" ALIGN=LEFT><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT>Min Lock / Elevation to Fix
				Ambiguity</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT>Set the minimum lock count and the
				minimum elevation angle (deg) to fix integer ambiguity. If the
				lock count or the elevation angle is less than the value, the
				ambiguity is excluded from the fixed integer vector.</P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>pos2-</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>arlockcnt,</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT><FONT FACE="Courier New, serif"><B>arelmask</B></FONT></P>
			</TD>
			<TD WIDTH=86>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">Default
				value:</P>
				<P CLASS="western" ALIGN=LEFT>0, 0</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT>Min Fix / Elevation to Hold
				Ambiguity</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT>If you select &quot;Fix and Hold&quot;
				mode for Integer Ambiguity Resolution, set the minimum fix count
				and the minimum elevation angle (deg) to hold ambiguity.</P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>pos2-</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>arminfix,</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT><FONT FACE="Courier New, serif"><B>elmaskhold</B></FONT></P>
			</TD>
			<TD WIDTH=86>
				<P CLASS="western" ALIGN=LEFT>Default value: 10, 0</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT>Outage to Reset Ambiguity/ Slip
				Thres</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT>Set the outage count to reset
				ambiguity. If the data outage count is over the value, the
				estimated ambiguity is reset to the initial value. And set the
				cycle-slip threshold (m) of geometry-free LC carrier-phase
				difference between epochs.</P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>pos2-</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>aroutcnt,</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>pos2-</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT><FONT FACE="Courier New, serif"><B>slipthres</B></FONT></P>
			</TD>
			<TD WIDTH=86>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">Default
				value:</P>
				<P CLASS="western" ALIGN=LEFT>5, 0.05</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT>Max Age of Differential</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT>Set the maximum value of age of
				differential (s) between the rover and the base station.</P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>pos2-</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT><FONT FACE="Courier New, serif"><B>maxage</B></FONT></P>
			</TD>
			<TD WIDTH=86>
				<P CLASS="western" ALIGN=LEFT>Default value: 30</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT>Sync Solution</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">Set time
				synchronization mode of solutions:</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">- OFF:
				Minimum latency mode. The solution is output</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">  soon
				after rover data input. The delayed base station</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">  or
				correction data are extrapolated to the rover time.</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">- ON:
				Matched solution mode. The solution is output</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">  after
				both rover data and base station or correction</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">  data
				prepared. The solution time may be behind the</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">  rover
				time with a certain delay.</P>
				<P CLASS="western" ALIGN=LEFT>This feature is not implemented in
				ver.2.4.2.</P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>pos2-</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT><FONT FACE="Courier New, serif"><B>syncsol</B></FONT></P>
			</TD>
			<TD WIDTH=86>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">N/A to
				RTKPOST and Single mode</P>
				<P CLASS="western" ALIGN=LEFT>Default value: OFF</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">Reject
				Threshold</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">of GDOP/</P>
				<P CLASS="western" ALIGN=LEFT>Innov.</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT>Set the reject threshold of GDOP
				and innovation (pre-fit residual) (m). If the GDOP or the
				innovation is over the value, the observable is excluded for the
				estimation process as an outlier.</P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>pos2-</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>rejgdop,</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>rejionno</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT><BR>
				</P>
			</TD>
			<TD WIDTH=86>
				<P CLASS="western" ALIGN=LEFT>Default value: 30, 30</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">Number
				of</P>
				<P CLASS="western" ALIGN=LEFT>Iteration</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT>Set the number of iteration in the
				measurement update of the estimation filter. If the baseline
				length is very short like 1 m, the iteration may be effective to
				handle the nonlinearity of measurement equation.</P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>pos2-</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT><FONT FACE="Courier New, serif"><B>niter</B></FONT></P>
			</TD>
			<TD WIDTH=86>
				<P CLASS="western" ALIGN=LEFT>Default value: 1</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">Baseline
				Length</P>
				<P CLASS="western" ALIGN=LEFT>Constraint 
				</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT>If Moving-Base mode, check and set
				the constraint of the baseline length. Fill in the length in m
				and the standard deviation (m) of the constraint.</P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>pos2-</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>baselen,</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT><FONT FACE="Courier New, serif"><B>basesig</B></FONT></P>
			</TD>
			<TD WIDTH=86>
				<P CLASS="western" ALIGN=LEFT><BR>
				</P>
			</TD>
		</TR>
	</TBODY>
</TABLE>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
<BR>
</P>
<OL START=3>
	<LI><P STYLE="margin-bottom: 0in; page-break-before: always">Output</P>
</OL>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><IMG SRC="manual_html_6b6abfd2.png" ALIGN=BOTTOM WIDTH=318 HEIGHT=258 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in">Figure 3.5-3   Options
Dialog (Output) of RTKNAVI and RTKPOST</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><BR>
</P>
<TABLE WIDTH=582 BORDER=1 BORDERCOLOR="#00000a" CELLPADDING=7 CELLSPACING=1 FRAME=HSIDES RULES=ROWS>
	<COL WIDTH=75>
	<COL WIDTH=285>
	<COL WIDTH=75>
	<COL WIDTH=86>
	<THEAD>
		<TR>
			<TD WIDTH=75 HEIGHT=7>
				<P CLASS="western" ALIGN=CENTER>Item</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=CENTER>Descriptions</P>
			</TD>
			<TD WIDTH=75 VALIGN=TOP>
				<P CLASS="western" ALIGN=CENTER>Configuration File</P>
			</TD>
			<TD WIDTH=86>
				<P CLASS="western" ALIGN=CENTER>Notes</P>
			</TD>
		</TR>
	</THEAD>
	<TBODY>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT>Solution Format</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">Set the
				output solution format.</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">-
				Lat/Lon/Height : Latitude, longitude and height</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">-
				X/Y/Z-ECEF : X/Y/Z components of ECEF</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"> 
				coordinates</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">-
				E/N/U-Baseline: E/N/U components of baseline</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">  vector</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">-
				NMEA0183 : NMEA GPRMC, GPGGA, GPGSA,</P>
				<P CLASS="western" ALIGN=LEFT>  GLGSA, GAGSA, GPGSV, GLGSV and
				GAGSV</P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>out-</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT><FONT FACE="Courier New, serif"><B>solformat</B></FONT></P>
			</TD>
			<TD WIDTH=86>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">For
				RTKNAVI,</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">specify
				options as Output Streams</P>
				<P CLASS="western" ALIGN=LEFT>setting.</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT>Output Header</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT>Set whether the header is output or
				not.</P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>out-</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT><FONT FACE="Courier New, serif"><B>outhead</B></FONT></P>
			</TD>
			<TD WIDTH=86>
				<P CLASS="western" ALIGN=LEFT>N/A to NMEA</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">Output
				Processing</P>
				<P CLASS="western" ALIGN=LEFT>Options</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT>Set whether the processing options
				are output or not.</P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>out-</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT><FONT FACE="Courier New, serif"><B>outopt</B></FONT></P>
			</TD>
			<TD WIDTH=86>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">RTKPOST
				only</P>
				<P CLASS="western" ALIGN=LEFT>N/A to NMEA</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT>Time Format</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">Set the
				format of time</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">-
				ssssssss.sss GPST : GPS week and time of week</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">-
				hh:mm:ss GPST : yyyy/mm/dd hh:mm:ss GPST</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">-
				hh:mm:ss UTC : yyyy/mm/dd hh:mm:ss UTC</P>
				<P CLASS="western" ALIGN=LEFT>- hh:mm:ss JST : yyyy/mm/dd
				hh:mm:ss JST</P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>out-</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>timesys,</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT><FONT FACE="Courier New, serif"><B>timeform</B></FONT></P>
			</TD>
			<TD WIDTH=86>
				<P CLASS="western" ALIGN=LEFT>N/A to NMEA</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT># of Decimals</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT>Set number of decimals in the time
				format</P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>out-</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT><FONT FACE="Courier New, serif"><B>timendec</B></FONT></P>
			</TD>
			<TD WIDTH=86>
				<P CLASS="western" ALIGN=LEFT>N/A to NMEA</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT>Latitude/ Longitude Format</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">Set the
				formats of latitude and longitude if the solution format is set
				to Lat/Lon/Height.</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">-
				ddd.dddddddd : Degree</P>
				<P CLASS="western" ALIGN=LEFT>- ddd mm ss.sss : Degree minute
				second</P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>out-</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT><FONT FACE="Courier New, serif"><B>degform</B></FONT></P>
			</TD>
			<TD WIDTH=86>
				<P CLASS="western" ALIGN=LEFT>N/A to NMEA</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT>Field Separator</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT>Set the separator for fields.</P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>out-</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT><FONT FACE="Courier New, serif"><B>fieldsep</B></FONT></P>
			</TD>
			<TD WIDTH=86>
				<P CLASS="western" ALIGN=LEFT>N/A to NMEA</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT>Datum</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">Set the
				datum if the solution format option is set to Lat/Lon/Height.</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><SPAN LANG="de-DE">-
				WGS84 : WGS84 datum</SPAN></P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><SPAN LANG="de-DE">-
				Tokyo : Tokyo datum</SPAN></P>
				<P CLASS="western" ALIGN=LEFT> (current version supports only
				WGS84)</P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
			<TD WIDTH=86>
				<P CLASS="western" ALIGN=LEFT><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT>Height</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">Set the
				type of height.</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">-
				Ellipsoidal : Ellipsoidal height</P>
				<P CLASS="western" ALIGN=LEFT>- Geodetic : Geodetic height</P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT><FONT FACE="Courier New, serif"><B>out-height</B></FONT></P>
			</TD>
			<TD WIDTH=86>
				<P CLASS="western" ALIGN=LEFT><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT>Geoid Model</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">Set the
				geoid model if the Height option is set to Geodetic.</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><SPAN LANG="da-DK">-
				Internal: Internal geoid model</SPAN></P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><SPAN LANG="da-DK">-
				EGM96-BE (15&quot;) : EGM96 (15&quot; x 15&quot; grid) *1</SPAN></P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><SPAN LANG="da-DK">-
				EGM2008-SE (2.5&quot;) : EGM2008 (2.5 x 2.5&quot; grid) *2</SPAN></P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><SPAN LANG="da-DK">-
				EGM2008-SE (1&quot;): EGM2008 (1 x 1&quot; grid) *2</SPAN></P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><SPAN LANG="da-DK">-
				GSI2000 (1x1.5&quot;): GSI2000 (1x1.5&quot; grid) *3</SPAN></P>
				<P CLASS="western" ALIGN=LEFT>If using external geoid model,
				specify the geoid file path in &quot;Files&quot; tab.</P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT><FONT FACE="Courier New, serif"><B>out-geoid</B></FONT></P>
			</TD>
			<TD WIDTH=86>
				<P CLASS="western" ALIGN=LEFT><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">Solution
				for Static</P>
				<P CLASS="western" ALIGN=LEFT>Mode</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">Set the
				solution type for Static or PPP-Static mode</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><SPAN LANG="da-DK">-
				All: all solutions for the processing period are</SPAN></P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"> 
				<SPAN LANG="da-DK">outputted</SPAN></P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><SPAN LANG="da-DK">-
				Single: Only one solution for the processing period is</SPAN></P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"> 
				<SPAN LANG="da-DK">output. The time of solution is first epoch in
				the</SPAN></P>
				<P CLASS="western" ALIGN=LEFT>  <SPAN LANG="da-DK">processing
				period. </SPAN>
				</P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>out-</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT><FONT FACE="Courier New, serif"><B>solstatic</B></FONT></P>
			</TD>
			<TD WIDTH=86>
				<P CLASS="western" ALIGN=LEFT>RTKPOST only</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT>NMEA Interval (s) RMC/GGA</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT>Set the output interval of NMEA
				GPRMC, GPGGA messages 
				</P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>out-</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT><FONT FACE="Courier New, serif"><B>nmeaintv1</B></FONT></P>
			</TD>
			<TD WIDTH=86>
				<P CLASS="western" ALIGN=LEFT>RTKNAVI only</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">NMEA
				Interval (s)</P>
				<P CLASS="western" ALIGN=LEFT>GSA/GSV</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT>Set the output interval of NMEA
				GPGSA, GLGSA, GAGSA, GPGSV, GLGSV, GAGSV messages 
				</P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>out-</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT><FONT FACE="Courier New, serif"><B>nmeaintv2</B></FONT></P>
			</TD>
			<TD WIDTH=86>
				<P CLASS="western" ALIGN=LEFT>RTKNAVI only</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">Output
				Solution</P>
				<P CLASS="western" ALIGN=LEFT>Status</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT>Set the output level of the
				solution status file. The solution status file contains estimated
				states and residuals. The solution status file is created in the
				current directory (RTKNAVI) or in the output file directory
				(RTKPOST).</P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>out-</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT><FONT FACE="Courier New, serif"><B>outstat</B></FONT></P>
			</TD>
			<TD WIDTH=86>
				<P CLASS="western" ALIGN=LEFT><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT>Output Debug Trace</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT>Set the output level of debug trace
				file. If setting OFF, any debug trace file is not output. The
				debug trace file is created in the current directory (RTKNAVI) or
				in the output file directory (RTKPOST).</P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
			<TD WIDTH=86>
				<P CLASS="western" ALIGN=LEFT><BR>
				</P>
			</TD>
		</TR>
	</TBODY>
</TABLE>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><BR>
</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in">*1 WW15MGH.DAC
(<FONT COLOR="#000000"><I>http://earth-info.nga.mil/GandG/wgs84/gravitymod/egm96/binary/binarygeoid.html</I></FONT>
)</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><SPAN LANG="da-DK">*2
Und_min1x1_egm2008_isw=82_WGS84_TideFree_SE, 
Und_min2.5x2.5_egm2008_isw=82_WGS84_TideFree_SE</SPAN></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><SPAN LANG="da-DK">(</SPAN><FONT COLOR="#000000"><SPAN LANG="da-DK"><I>http://earth-info.nga.mil/GandG/wgs84/gravitymod/egm2008/egm08_wgs84.html</I></SPAN></FONT><SPAN LANG="da-DK"><I>
</I></SPAN><SPAN LANG="da-DK">)</SPAN></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><SPAN LANG="da-DK">*3
gsigeome.ver4
(</SPAN><FONT COLOR="#000000"><SPAN LANG="da-DK"><I>http://vldb.gsi.go.jp/sokuchi/geoid/download/down.html</I></SPAN></FONT><FONT COLOR="#000000"><SPAN LANG="da-DK">)</SPAN></FONT><SPAN LANG="da-DK">
</SPAN>
</P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
<BR>
</P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
<BR>
</P>
<OL START=4>
	<LI><P STYLE="margin-bottom: 0in; page-break-before: always">Statistics</P>
</OL>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><IMG SRC="manual_html_54d59c3b.png" ALIGN=BOTTOM WIDTH=318 HEIGHT=258 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in">Figure 3.5-4   Options
Dialog (Statistics) of RTKNAVI and RTKPOST</P>
<P CLASS="western" ALIGN=CENTER STYLE="margin-bottom: 0in"><BR>
</P>
<TABLE WIDTH=582 BORDER=1 BORDERCOLOR="#00000a" CELLPADDING=7 CELLSPACING=1 FRAME=HSIDES RULES=ROWS>
	<COL WIDTH=75>
	<COL WIDTH=285>
	<COL WIDTH=75>
	<COL WIDTH=86>
	<THEAD>
		<TR>
			<TD WIDTH=75 HEIGHT=7>
				<P CLASS="western" ALIGN=CENTER>Item</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=CENTER>Descriptions</P>
			</TD>
			<TD WIDTH=75 VALIGN=TOP>
				<P CLASS="western" ALIGN=CENTER>Configuration File</P>
			</TD>
			<TD WIDTH=86>
				<P CLASS="western" ALIGN=CENTER>Notes</P>
			</TD>
		</TR>
	</THEAD>
	<TBODY>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT>Measurement Errors 
				</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT><BR>
				</P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT><BR>
				</P>
			</TD>
			<TD WIDTH=86>
				<P CLASS="western" ALIGN=LEFT><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT>Code/Carrier-Phase Error Rate L1/L2</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT>Set the ratio of standard
				deviations of pseudorange errors to carrier-phase errors for L1
				and L2/L5/L6.</P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>stats-</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>eratio1,</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT><FONT FACE="Courier New, serif"><B>eratio2</B></FONT></P>
			</TD>
			<TD WIDTH=86>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">Default
				value: 100,</P>
				<P CLASS="western" ALIGN=LEFT>100</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT>Carrier-Phase Error</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT>Set the base term of carrier-phase
				error standard deviation (m).</P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>stats-</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT><FONT FACE="Courier New, serif"><B>errphase</B></FONT></P>
			</TD>
			<TD WIDTH=86>
				<P CLASS="western" ALIGN=LEFT>Default value: 0.003</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT>Carrier-Phase Error/sinEl</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT>Set the elevation dependent term of
				carrier-phase error <SPAN LANG="da-DK">standard deviation
				(m/sin(el)).</SPAN></P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><SPAN LANG="da-DK"><B>stats-</B></SPAN></FONT></P>
				<P CLASS="western" ALIGN=LEFT><FONT FACE="Courier New, serif"><SPAN LANG="da-DK"><B>errphaseel</B></SPAN></FONT></P>
			</TD>
			<TD WIDTH=86>
				<P CLASS="western" ALIGN=LEFT><SPAN LANG="da-DK">Default value:
				0.003</SPAN></P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT>Carrier-Phase Error/Baseline</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT>Set the baseline-length dependent
				term of carrier-phase error standard deviation (m/10km).</P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>stats-</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT><FONT FACE="Courier New, serif"><B>errphasebl</B></FONT></P>
			</TD>
			<TD WIDTH=86>
				<P CLASS="western" ALIGN=LEFT>Default value: 0</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT>Doppler Frequency</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT>Set the standard deviation of
				Doppler errors (Hz) (Current version does not use the value)</P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>stats-</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT><FONT FACE="Courier New, serif"><B>errdoppler</B></FONT></P>
			</TD>
			<TD WIDTH=86>
				<P CLASS="western" ALIGN=LEFT>Default value: 1</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT>Process Noises</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT><BR>
				</P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT><BR>
				</P>
			</TD>
			<TD WIDTH=86>
				<P CLASS="western" ALIGN=LEFT><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">Receiver
				Accel</P>
				<P CLASS="western" ALIGN=LEFT>Horiz/Vertical</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT>Set the process noise standard
				deviation of the receiver acceleration as the horizontal or
				vertical component. (m/s<SUP>2</SUP>/sqrt(s)). If Receiver
				Dynamics is set to OFF, they are not used.</P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>stats-</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>prnaccelh,</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT><FONT FACE="Courier New, serif"><B>prnaccelv</B></FONT></P>
			</TD>
			<TD WIDTH=86>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">Default
				value:</P>
				<P CLASS="western" ALIGN=LEFT>1 and 0.1</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT>Carrier-Phase Bias</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">Set the
				process noise standard deviation of carrier-phase</P>
				<P CLASS="western" ALIGN=LEFT>bias (ambiguity) (cycle/sqrt(s)).</P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>stats-</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT><FONT FACE="Courier New, serif"><B>prnbias</B></FONT></P>
			</TD>
			<TD WIDTH=86>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">Default
				value:</P>
				<P CLASS="western" ALIGN=LEFT>1E-4</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT>Vertical Ionospheric Delay</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT>Set the process noise standard
				deviation of vertical ionospheric delay per 10 km baseline
				(m/sqrt(s)).</P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>stats-</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT><FONT FACE="Courier New, serif"><B>prniono</B></FONT></P>
			</TD>
			<TD WIDTH=86>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">Default
				value:</P>
				<P CLASS="western" ALIGN=LEFT>1E-3</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT>Zenith Tropospheric Delay</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT>Set the process noise standard
				deviation of zenith tropospheric delay (m/sqrt(s)).</P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>stats-</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT><FONT FACE="Courier New, serif"><B>prntrop</B></FONT></P>
			</TD>
			<TD WIDTH=86>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">Default
				value:</P>
				<P CLASS="western" ALIGN=LEFT>1E-4</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">Satellite
				Clock</P>
				<P CLASS="western" ALIGN=LEFT>Stability</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT>Set the satellite clock stability
				(s/s). The value is used for interpolation of base-station
				observables.</P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>stats-</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT><FONT FACE="Courier New, serif"><B>clkstab</B></FONT></P>
			</TD>
			<TD WIDTH=86>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">Default
				value:</P>
				<P CLASS="western" ALIGN=LEFT>5E-12</P>
			</TD>
		</TR>
	</TBODY>
</TABLE>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<OL START=5>
	<LI><P ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">Positions</P>
</OL>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" ALIGN=CENTER STYLE="margin-bottom: 0in"><IMG SRC="manual_html_m102201f0.png" ALIGN=BOTTOM WIDTH=318 HEIGHT=258 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in">Figure 3.5-5   Options
Dialog (Positions) of RTKNAVI and RTKPOST</P>
<P CLASS="western" ALIGN=CENTER STYLE="margin-bottom: 0in"><BR>
</P>
<TABLE WIDTH=582 BORDER=1 BORDERCOLOR="#00000a" CELLPADDING=7 CELLSPACING=1 FRAME=HSIDES RULES=ROWS>
	<COL WIDTH=75>
	<COL WIDTH=285>
	<COL WIDTH=75>
	<COL WIDTH=86>
	<THEAD>
		<TR>
			<TD WIDTH=75 HEIGHT=7>
				<P CLASS="western" ALIGN=CENTER>Item</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=CENTER>Descriptions</P>
			</TD>
			<TD WIDTH=75 VALIGN=TOP>
				<P CLASS="western" ALIGN=CENTER>Configuration File</P>
			</TD>
			<TD WIDTH=86>
				<P CLASS="western" ALIGN=CENTER>Notes</P>
			</TD>
		</TR>
	</THEAD>
	<TBODY>
		<TR VALIGN=TOP>
			<TD WIDTH=75 HEIGHT=10>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">Rover</P>
				<P CLASS="western" ALIGN=LEFT><BR>
				</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT><BR>
				</P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT><BR>
				</P>
			</TD>
			<TD WIDTH=86>
				<P CLASS="western" ALIGN=LEFT><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">Lat/Lon/</P>
				<P CLASS="western" ALIGN=LEFT>Height (deg/m)</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT>Set the position of the rover
				antenna if the rover antenna is fixed. See the same field for
				Base Station.</P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>ant1-</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT><FONT FACE="Courier New, serif"><B>postype,
				pos1, pos2, pos3</B></FONT></P>
			</TD>
			<TD WIDTH=86>
				<P CLASS="western" ALIGN=LEFT><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT>Antenna Type</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">Select
				the type of the rover antenna.</P>
				<P CLASS="western" ALIGN=LEFT>To select the antenna type, set the
				Receiver Antenna PCV File path in Files. If &quot;<FONT FACE="Courier New, serif"><B>*</B></FONT>&quot;
				is used, antenna type and antenna delta are recognized by the
				antenna information of RINEX OBS header (RTKPOST) or RTCM antenna
				information (RTKNAVI).</P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>ant1-</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT><FONT FACE="Courier New, serif"><B>anttype</B></FONT></P>
			</TD>
			<TD WIDTH=86>
				<P CLASS="western" ALIGN=LEFT><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT>Delta-E/N/U</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT>Set the delta position of the rover
				antenna as the E/N/U offsets of ARP (antenna reference point)
				position with refer to the marker (m). 
				</P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>ant1-</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>antdele,</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>antdeln,</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT><FONT FACE="Courier New, serif"><B>antdelu</B></FONT></P>
			</TD>
			<TD WIDTH=86>
				<P CLASS="western" ALIGN=LEFT><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=75 HEIGHT=7>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">Base
				Station</P>
				<P CLASS="western" ALIGN=LEFT><BR>
				</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT><BR>
				</P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT><BR>
				</P>
			</TD>
			<TD WIDTH=86>
				<P CLASS="western" ALIGN=LEFT><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT>Lat/Lon/Height (deg/m)</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">Set the
				position of the base-station antenna.</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">-
				Lat/Lon/Height (deg/m): Latitude/longitude/height</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">  in
				degree and m</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">-
				Lat/Lon/Height (dms/m): Latitude/longitude/height</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">  in
				degree/minute/second and m</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">-
				X/Y/Z-ECEF (m): X/Y/Z components in ECEF frame.</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">- RTCM
				Station Position: Use the antenna position</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"> 
				included in RTCM messages *</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">-
				Average  of Single-Pos: Use the average of single</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">  point
				solutions **</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">- Get
				from Position File: Use the position in the</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"> 
				position file. The station is searched by using the</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">  head
				4-character ID of the rover observation data file</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">  path.
				**</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">- RINEX
				Header Position:  Use the approximate</P>
				<P CLASS="western" ALIGN=LEFT>  position in RINEX OBS header. **</P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>ant2-</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT><FONT FACE="Courier New, serif"><B>postype,
				pos1, pos2, pos3</B></FONT></P>
			</TD>
			<TD WIDTH=86>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">Height
				is specified as ellipsoidal height</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">*
				RTKNAVI only</P>
				<P CLASS="western" ALIGN=LEFT>** RTKPOST only</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT>Antenna Type</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">Select
				the type of the base-station antenna.</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">To
				select the antenna type, set Receiver Antenna PCV</P>
				<P CLASS="western" ALIGN=LEFT>File in Files. If &quot;<FONT FACE="Courier New, serif"><B>*</B></FONT>&quot;
				is used, antenna type and antenna delta are recognized by the
				antenna information of RINEX OBS header (RTKPOST) or RTCM antenna
				information (RTKNAVI).</P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>ant2-</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT><FONT FACE="Courier New, serif"><B>anttype</B></FONT></P>
			</TD>
			<TD WIDTH=86>
				<P CLASS="western" ALIGN=LEFT><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT>Delta-E/N/U</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT>Set the delta position of the
				base-station antenna as E/N/U offsets of ARP position with refer
				to the marker (m). 
				</P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>ant2-</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>antdele,</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>antdeln,</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT><FONT FACE="Courier New, serif"><B>antdelu</B></FONT></P>
			</TD>
			<TD WIDTH=86>
				<P CLASS="western" ALIGN=LEFT><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western">Station Position File</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" STYLE="margin-bottom: 0in">Input the station
				position file path to retrieve the position from the station
				list. The station position file is a text file which contains the
				multiple lines. Each line represents a record for a station. A
				record contains:</P>
				<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>-
				Latitude (deg)</B></FONT></P>
				<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>-
				Longitude (deg)</B></FONT></P>
				<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>-
				Ellipsoidal height (m)</B></FONT></P>
				<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>-
				Station ID</B></FONT></P>
				<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>-
				Station name</B></FONT></P>
				<P CLASS="western" STYLE="margin-bottom: 0in">separated by
				spaces. The line starting &quot;<FONT FACE="Courier New, serif"><B>%</B></FONT>&quot;
				is treated as the comment line. An example station position file
				is found at <FONT FACE="Courier New, serif"><B>rtklib_&lt;ver&gt;\data\stations.pos</B></FONT>.</P>
				<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
				</P>
				<P CLASS="western" STYLE="margin-bottom: 0in">SINEX station
				positions can be used as well. An sample SINEX file is found at 
				</P>
				<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>rtklib_&lt;ver&gt;\data\igs10P1565_wocov.snx</B></FONT></P>
				<P CLASS="western"><BR>
				</P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>file-</B></FONT></P>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>staposfile</B></FONT></P>
			</TD>
			<TD WIDTH=86>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
	</TBODY>
</TABLE>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in">If you set Station Position File in
&quot;Files&quot; tab, you can select the potion of the rover or the
base-station antenna from the station list in &quot;Stations&quot;
dialog by pushing  ...  button. You can load Lat/Lon/Hgt format or
SINEX format file. The file type is automatically recognized. You can
search a station Id or Name with<BR>  Find  button with a specified
word in the Find field.</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><IMG SRC="manual_html_2b680a6f.png" ALIGN=BOTTOM WIDTH=359 HEIGHT=386 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in">Figure 3.5-6   Positions
Dialog of RTKNAVI and RTKPOST Options</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><BR>
</P>
<OL START=6>
	<LI><P STYLE="margin-bottom: 0in">Files</P>
</OL>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" ALIGN=CENTER STYLE="margin-bottom: 0in"><IMG SRC="manual_html_599be34.png" ALIGN=BOTTOM WIDTH=318 HEIGHT=258 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in">Figure 3.5-7   Options
Dialog (Files) of RTKNAVI and RTKPOST</P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
<BR>
</P>
<TABLE WIDTH=582 BORDER=1 BORDERCOLOR="#00000a" CELLPADDING=7 CELLSPACING=1 FRAME=HSIDES RULES=ROWS STYLE="page-break-before: always">
	<COL WIDTH=75>
	<COL WIDTH=285>
	<COL WIDTH=75>
	<COL WIDTH=86>
	<THEAD>
		<TR>
			<TD WIDTH=75 HEIGHT=7>
				<P CLASS="western" ALIGN=CENTER>Item</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=CENTER>Descriptions</P>
			</TD>
			<TD WIDTH=75 VALIGN=TOP>
				<P CLASS="western" ALIGN=CENTER>Configuration File</P>
			</TD>
			<TD WIDTH=86>
				<P CLASS="western" ALIGN=CENTER>Notes</P>
			</TD>
		</TR>
	</THEAD>
	<TBODY>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">Satellite
				Antenna</P>
				<P CLASS="western" ALIGN=LEFT>PCV File ANTEX</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">If you
				use the precise ephemeris or SSR correction, input the ANTEX
				antenna parameters file path for the satellite antenna PCV (phase
				center variation) correction. Usually use latest <FONT FACE="Courier New, serif"><B>igs08.atx
				</B></FONT>file provided by IGS.</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">An
				example of the ANTEX file is found at</P>
				<P CLASS="western" ALIGN=LEFT><FONT FACE="Courier New, serif"><B>rtklib_&lt;ver&gt;\data\igs08.atx</B></FONT>.</P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>file-</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT><FONT FACE="Courier New, serif"><B>satantfile</B></FONT></P>
			</TD>
			<TD WIDTH=86>
				<P CLASS="western" ALIGN=LEFT><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">Receiver
				Antenna</P>
				<P CLASS="western" ALIGN=LEFT>PCV File ANTEX or NGS PCV</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">If you
				apply the receiver antenna phase center offset and PCV
				correction, input ANTEX or NGS type antenna parameters file path.</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">An
				example of the antenna parameter file is found at</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>rtklib_&lt;ver&gt;\data\igs08.atx</B></FONT>.
								</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">or</P>
				<P CLASS="western" ALIGN=LEFT><FONT FACE="Courier New, serif"><B>rtklib_&lt;ver&gt;\data\ngs_abs.pcv</B></FONT>.</P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>file-</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT><FONT FACE="Courier New, serif"><B>rcvantfile</B></FONT></P>
			</TD>
			<TD WIDTH=86>
				<P CLASS="western" ALIGN=LEFT><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT>Geoid Data File</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT>Input the file path of the geoid
				data file if selecting the external model as Geoid Model.</P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>file-</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT><FONT FACE="Courier New, serif"><B>geoidfile</B></FONT></P>
			</TD>
			<TD WIDTH=86>
				<P CLASS="western" ALIGN=LEFT><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT>DCB Data File</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">Input
				the file path of DCB correction for PPP in CODE format.</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">An
				example of the antenna parameter file is found at:</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>rtklib_&lt;ver&gt;\data\P1C1_ALL.DCB</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>rtklib_&lt;ver&gt;\data\P2C2.DCB</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT><FONT FACE="Courier New, serif"><B>rtklib_&lt;ver&gt;\data\P1P2_ALL.DCB</B></FONT></P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>file-</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT><FONT FACE="Courier New, serif"><B>dcbfile</B></FONT></P>
			</TD>
			<TD WIDTH=86>
				<P CLASS="western" ALIGN=LEFT><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT>EOP Data File</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT>Input the file path of an EOP data
				file. The format of the EOP data file shall be IGS ERP format
				version. 2 <SUP>[62]</SUP>.</P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>file-</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT><FONT FACE="Courier New, serif"><B>eopfile</B></FONT></P>
			</TD>
			<TD WIDTH=86>
				<P CLASS="western" ALIGN=LEFT><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT>Ocean Loading BLQ Format</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">Input
				the file path of an OTL coefficients file. The format of the OTL
				coefficients file is BLQ format.<SUP>[63]</SUP></P>
				<P CLASS="western" ALIGN=LEFT><BR>
				</P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>file-</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT><FONT FACE="Courier New, serif"><B>blqfile</B></FONT></P>
			</TD>
			<TD WIDTH=86>
				<P CLASS="western" ALIGN=LEFT><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT>Google Earth Exe File</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT>Input the execution file path of
				Google Earth.</P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
			<TD WIDTH=86>
				<P CLASS="western" ALIGN=LEFT>RTKPOST only</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT>FTP/HTTP Local Directory</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT>Input the local directory for
				FTP/HTTP download. The downloaded files are save in the
				directory. 
				</P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>file-</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT><FONT FACE="Courier New, serif"><B>tempdir</B></FONT></P>
			</TD>
			<TD WIDTH=86>
				<P CLASS="western" ALIGN=LEFT>RTKNAVI only</P>
			</TD>
		</TR>
	</TBODY>
</TABLE>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
<BR>
</P>
<OL START=7>
	<LI><P STYLE="margin-bottom: 0in; page-break-before: always">Misc
	(RTKNAVI)</P>
</OL>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><IMG SRC="manual_html_m63bf5f90.png" ALIGN=BOTTOM WIDTH=318 HEIGHT=258 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in">Figure 3.5-8   Options
Dialog (Misc) of RTKNAVI</P>
<P CLASS="western" ALIGN=CENTER STYLE="margin-bottom: 0in"><BR>
</P>
<TABLE WIDTH=582 BORDER=1 BORDERCOLOR="#00000a" CELLPADDING=7 CELLSPACING=1 FRAME=HSIDES RULES=ROWS>
	<COL WIDTH=75>
	<COL WIDTH=285>
	<COL WIDTH=75>
	<COL WIDTH=86>
	<THEAD>
		<TR>
			<TD WIDTH=75 HEIGHT=7>
				<P CLASS="western" ALIGN=CENTER>Item</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=CENTER>Descriptions</P>
			</TD>
			<TD WIDTH=75 VALIGN=TOP>
				<P CLASS="western" ALIGN=CENTER>Configuration File</P>
			</TD>
			<TD WIDTH=86>
				<P CLASS="western" ALIGN=CENTER>Notes</P>
			</TD>
		</TR>
	</THEAD>
	<TBODY>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT>Processing Cycle/ Buffer Size</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">Set the
				processing cycle time of in ms. Usually set 100 ms or less value.</P>
				<P CLASS="western" ALIGN=LEFT>Set the input message buffer size
				in bytes. Usually set it to 32768 or more.</P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>misc-</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT><FONT FACE="Courier New, serif"><B>svrcycle</B></FONT></P>
			</TD>
			<TD WIDTH=86>
				<P CLASS="western" ALIGN=LEFT><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT>Timeout/ Re-Connect Interval</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT>Set the timeout and re-connect
				interval for TCP client and NTRIP client connections in ms. If
				the timeout time expired without sever response, RTKNAVI retries
				to connect to server after waiting for the re-connect interval.</P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>misc-</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>timeout,</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT><FONT FACE="Courier New, serif"><B>reconnect</B></FONT></P>
			</TD>
			<TD WIDTH=86>
				<P CLASS="western" ALIGN=LEFT><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT>NMEA Cycle/ File Swap Margin</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">Set the
				NMEA GPGGA transmission cycle to NRTK server in ms.</P>
				<P CLASS="western" ALIGN=LEFT>If output or log file swap enabled,
				set the overlapped periods between the previous and the new
				output files in second. If you set it to 0, the periods of these
				files are not overlapped. This feature is to avoid the missing of
				transient data by the output file swapping.</P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>misc-</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT><FONT FACE="Courier New, serif"><B>nmeacycle</B></FONT></P>
			</TD>
			<TD WIDTH=86>
				<P CLASS="western" ALIGN=LEFT><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">Solution
				Buffer/Log</P>
				<P CLASS="western" ALIGN=LEFT>Size</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT>Set the internal solution buffer
				size and log size in epochs. To increase the length of the
				receiver trajectory on &quot;RTK Map&quot;, increase the solution
				buffer size.</P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>misc-</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT><FONT FACE="Courier New, serif"><B>buffsize</B></FONT></P>
			</TD>
			<TD WIDTH=86>
				<P CLASS="western" ALIGN=LEFT><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT>Navigation Message Selection</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">Select
				navigation messages to be used.</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">- (1)
				All: In any of the input streams</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">- (2)
				Rover: In the rover receiver stream</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">- (3)
				Base Station: In the base station receiver stream</P>
				<P CLASS="western" ALIGN=LEFT>- (4) Correction: In the correction
				stream</P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>misc-</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT><FONT FACE="Courier New, serif"><B>navmsgsel</B></FONT></P>
			</TD>
			<TD WIDTH=86>
				<P CLASS="western" ALIGN=LEFT><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">SBAS
				Satellite</P>
				<P CLASS="western" ALIGN=LEFT>Selection</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">If SBAS
				DGPS correction enabled, input SBAS satellite PRN number to be
				used. If you input 0, all available SBAS satellites are used.</P>
				<P CLASS="western" ALIGN=LEFT><BR>
				</P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>misc-</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT><FONT FACE="Courier New, serif"><B>sbasatsel</B></FONT></P>
			</TD>
			<TD WIDTH=86>
				<P CLASS="western" ALIGN=LEFT>Default: 52001</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT>Monitor Port</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT>Set monitor port number. The
				monitor port is TCP server port to connect from outside or by
				RTKPLOT for real-time solution monitor. If multiple instances of 
				RTKNAVI are generated, the following numbers are used
				automatically. If 0 is set, the monitor port is not used.</P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
			<TD WIDTH=86>
				<P CLASS="western" ALIGN=LEFT><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT>HTTP/NTRIP Proxy</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT>Set HTTP/NTRIP proxy server address
				and port number as<FONT FACE="Courier New, serif"><B>
				&lt;address&gt;:&lt;port&gt; f</B></FONT>orm to connect the NTRIP
				Caster via a HTTP-Proxy server.</P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>misc-</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT><FONT FACE="Courier New, serif"><B>proxyaddr</B></FONT></P>
			</TD>
			<TD WIDTH=86>
				<P CLASS="western" ALIGN=LEFT><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT>Solution Font</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT>Select the font of the solution
				display in the main window.</P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
			<TD WIDTH=86>
				<P CLASS="western" ALIGN=LEFT><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT>TLE Data</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">Specify
				NORAD TLE (two line element) satellite orbit element data file.
				TLE data are used to compute satellite positions for skyplot if
				the satellite ephemeris is unavailable. Both of two line format
				or three line format of TLE data can be used. A sample TLE data
				can be found at:</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>rtklib_&lt;ver&gt;/data/</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT>    <FONT FACE="Courier New, serif"><B>catalbe_2l_2013_01_09_pm.txt</B></FONT>.</P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
			<TD WIDTH=86>
				<P CLASS="western" ALIGN=LEFT>*1</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT>Sat No</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">Specify
				the satellite number file which is to connect GNSS satellite/PRN
				numbers and TLE satellite catalog numbers in NORAD TLE data file.
				A sample satellite number file can be found at</P>
				<P CLASS="western" ALIGN=LEFT><FONT FACE="Courier New, serif"><B>rtklib_&lt;ver&gt;/data/TLE_GNSS_SATNO.txt</B></FONT>.</P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
			<TD WIDTH=86>
				<P CLASS="western" ALIGN=LEFT><BR>
				</P>
			</TD>
		</TR>
	</TBODY>
</TABLE>
<P ALIGN=CENTER STYLE="margin-left: 0.25in; margin-bottom: 0in">*1  
To obtain the latest TLE data file, refer the following URLs:</P>
<P ALIGN=CENTER STYLE="margin-left: 0.5in; margin-bottom: 0in">(a)
CelesTrack:  <I>http://celestrak.com</I></P>
<P ALIGN=CENTER STYLE="margin-left: 0.5in; margin-bottom: 0in">(b)
SpaceTrack:  <I>http://www.space-track.org</I></P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<OL START=8>
	<LI><P STYLE="margin-bottom: 0in">Misc (RTKPOST)</P>
</OL>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><IMG SRC="manual_html_4992d78c.png" ALIGN=BOTTOM WIDTH=318 HEIGHT=258 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in">Figure 3.5-9   Options
Dialog (Misc) of RTKPOST</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><BR>
</P>
<TABLE WIDTH=582 BORDER=1 BORDERCOLOR="#00000a" CELLPADDING=7 CELLSPACING=1 FRAME=HSIDES RULES=ROWS>
	<COL WIDTH=75>
	<COL WIDTH=285>
	<COL WIDTH=75>
	<COL WIDTH=86>
	<THEAD>
		<TR>
			<TD WIDTH=75 HEIGHT=7>
				<P CLASS="western" ALIGN=CENTER>Item</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=CENTER>Descriptions</P>
			</TD>
			<TD WIDTH=75 VALIGN=TOP>
				<P CLASS="western" ALIGN=CENTER>Configuration File</P>
			</TD>
			<TD WIDTH=86>
				<P CLASS="western" ALIGN=CENTER>Notes</P>
			</TD>
		</TR>
	</THEAD>
	<TBODY>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT>Time Interpolation of Base Station
				Observation Data</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT>Select ON to enable time
				interpolation of base station data. If selecting ON, the base
				station data are linearly interpolated to the rover epoch and DD
				(double- difference) is made with them. If not checked, nearest
				epoch of base station data is used for DD.</P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>misc-</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT><FONT FACE="Courier New, serif"><B>timeinterp</B></FONT></P>
			</TD>
			<TD WIDTH=86>
				<P CLASS="western" ALIGN=LEFT><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">SBAS
				Satellite</P>
				<P CLASS="western" ALIGN=LEFT>Selection</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">If SBAS
				DGPS correction enabled, input SBAS satellite</P>
				<P CLASS="western" ALIGN=LEFT>PRN number to be used. If you input
				0, all available SBAS satellites are used.</P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>misc-</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT><FONT FACE="Courier New, serif"><B>sbasatsel</B></FONT></P>
			</TD>
			<TD WIDTH=86>
				<P CLASS="western" ALIGN=LEFT><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT>RINEX Opt (Rover)</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">Specify
				RINEX read options for rover RINEX observation data as follows.
				Multiple options can be input separated by spaces. 
				</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><BR>
				</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>-GLss[=+n.nn]:
				select GPS signal ss</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>-RLss[=+n.nn]:
				select GLO signal ss</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>-ELss[=+n.nn]:
				select GAL signal ss</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>-JLss[=+n.nn]:
				select QZS signal ss</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>-CLss[=+n.nn]:
				select BDS signal ss</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>-SLss[=+n.nn]:
				select SBS signal ss</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><BR>
				</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>ss
				   : signal id (refer Appendix D.3)</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>=+n.nn:
				phase shift +n.nn (cycle) to be</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">       
				<FONT FACE="Courier New, serif"><B>add to carrier-phase
				observables</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><BR>
				</P>
				<P CLASS="western" ALIGN=LEFT>Without the option and multiple
				signals in a frequency, RTKLIB select a signal for a frequency
				according to the default priorities of signals. Refer Appendix
				D.4 Default Priorities of Multiple Signals.</P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>misc-</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT><FONT FACE="Courier New, serif"><B>rnxopt1</B></FONT></P>
			</TD>
			<TD WIDTH=86>
				<P CLASS="western" ALIGN=LEFT><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT>RINEX Opt (Base)</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT>Specify RINEX read options for
				base-station RINEX observation data same as the RINEX Opt
				(Rover). 
				</P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>misc-</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT><FONT FACE="Courier New, serif"><B>rnxopt2</B></FONT></P>
			</TD>
			<TD WIDTH=86>
				<P CLASS="western" ALIGN=LEFT><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT>Station ID List</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">For
				batch processing with multiple input files or multiple sessions,
				you can set input file paths or output file path containing the
				following keywords:</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><BR>
				</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>%Y,
				%y, %m, %d, %n, %W, %D, %h, %H, %r, %b</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><BR>
				</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">The
				keywords are replaced by the proper values or expanded for
				multiple session analysis.</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">To
				enable time keywords, set Time Start, Time End and Unit
				(optional) in the main window. For keywords <FONT FACE="Courier New, serif"><B>%r</B></FONT>,
				<FONT FACE="Courier New, serif"><B>%b</B></FONT> , input Rover
				List or Base Station List below.</P>
				<P CLASS="western" ALIGN=LEFT>For online reference, push &quot;<FONT FACE="Courier New, serif"><B>?</B></FONT>&quot;
				button.</P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT><BR>
				</P>
			</TD>
			<TD WIDTH=86>
				<P CLASS="western" ALIGN=LEFT><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT>Rovers</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT>Input the rover ID list to replace
				keyword <FONT FACE="Courier New, serif"><B>%r</B></FONT> in input
				and output file paths. The line starting with &quot;#&quot; is
				treated as a comment.</P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
			<TD WIDTH=86>
				<P CLASS="western" ALIGN=LEFT><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT>Base Stations</P>
			</TD>
			<TD WIDTH=285>
				<P CLASS="western" ALIGN=LEFT>Input the base station ID list to
				replace keyword <FONT FACE="Courier New, serif"><B>%b</B></FONT>
				in input and output file paths. The line starting with &quot;#&quot;
				is treated as a comment.</P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=LEFT><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
			<TD WIDTH=86>
				<P CLASS="western" ALIGN=LEFT><BR>
				</P>
			</TD>
		</TR>
	</TBODY>
</TABLE>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
<BR>
</P>
<H2 CLASS="western"><A NAME="__RefHeading__24387_755379278"></A><A NAME="_Toc352540057"></A>
3.6	Convert Receiver Raw Data to RINEX with RTKCONV</H2>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in">RINEX (Receiver Independent Exchange
Format) is a standard GPS/GNSS data format supported by many
receivers or GPS/GNSS post-processing analysis software. RTKLIB
post-processing analysis AP RTKPOST can also handle RINEX data files
as inputs. For preparing RINEX files, RTKLIB provides the converter
AP RTKCONV, which translates receiver raw, RTCM and BINEX messages to
RINEX OBS (observation data), RINEX NAV (GNSS navigation messages).
RTKCONV can also extract SBAS messages from the receiver raw data and
output the SBAS log file.</P>
<P STYLE="margin-bottom: 0in">The supported RINEX versions are 2.10,
2.11, 2.12, 3.00, 3.01 and 3.02 (draft) with RTKLIB extensions. Refer
Appendix B.2 for SBAS log files and Appendix D.1 for supported RINEX
files.</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<OL>
	<LI><P STYLE="margin-bottom: 0in">Execute the binary AP file 
	<FONT FACE="Courier New, serif"><B>&lt;install
	dir&gt;\rtklib_&lt;ver&gt;\bin\rtkconv.exe</B></FONT>. You can see
	the main window of RTKCONV.</P>
</OL>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><IMG SRC="manual_html_m13345ddb.png" ALIGN=BOTTOM WIDTH=368 HEIGHT=297 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in">Figure 3.6-1   Main Window
of RTKCONV</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<OL START=2>
	<LI><P STYLE="margin-bottom: 0in">Input the receiver raw data file
	path to the text field RTCM, RCV RAW or RINEX OBS. Fill in the file
	path directly or select the file with the file selection dialog by
	pushing  ...  button. You can also drag and drop the icon of the raw
	data file to the main window of RTKCONV. Supported receiver raw data
	formats are as follows. Refer Appendix D.2 for detailed supported
	messages for each format. Refer Appendix D.3 for the relationship to
	be used for conversion between multiple observation codes expressed
	in RINEX version 2, RINEX version 3, RTCM 3 MSM and BINEX.<BR><BR>(a)
	RTCM2		: RTCM 2.3<BR>(b) RTCM3		: RTCM 3.0, 3.1 (with amendment 1-5)
	and 3.2<BR>(c) NovAtel OEM6	: NovAtel OEM4/OEMV/OEM6 and OEMStar
	binary format<BR>(d) NovAtel OEM3	: NovAtel OEM3 (Millennium) binary
	format<BR>(e) u-blox		: u-blox LEA-4T, 5T, 6T binary format<BR>(f)
	Superstar II		: NovAtel Superstar II binary format<BR>(g)
	Hemisphere		: Hemisphere Crescent/Eclipse binary format<BR>(h)
	SkyTraq		: SkyTraq S1315F binary format<BR>(i) GW10		: Furuno
	GW-10-II/III binary format<BR>(j) Javad		: JAVAD GRIL/GREIS binary
	format<BR>(k) NVS BINR		: NVS NV08C BINR binary format<BR>(l)
	BINEX		: BINEX format (only big-endian, forward, regular CRC
	messages)<BR>(m) RINEX		: RINEX OBS/NAV format.<BR><BR> If the
	wild-card (<FONT FACE="Courier New, serif"><B>*</B></FONT>) is used
	in the file path, the wild-card is expanded to multiple files and
	they will be read. By setting &quot;RINEX&quot; as the input file
	format and setting output RINEX version, you can convert RINEX
	version  2 to version 3 or RINEX version 3 to version 2. In this
	case, you can extract and output RINEX data with selected
	satellites, signals, time span or time interval of input RINEX data.</P>
</OL>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<OL START=3>
	<LI><P STYLE="margin-bottom: 0in">Select the format with the pull
	down menu Format. If you select &quot;Auto&quot;, RTKCONV recognizes
	the file format according to the following file extensions.<BR><BR>(a)
	RTCM2		: <FONT FACE="Courier New, serif"><B>.rtcm2</B></FONT><BR>(b)
	RTCM3		: <FONT FACE="Courier New, serif"><B>.rtcm3</B></FONT><BR>(c)
	NovAtel OEM6	: <FONT FACE="Courier New, serif"><B>.gps<BR></B></FONT>(d)
	u-blox		: <FONT FACE="Courier New, serif"><B>.ubx</B></FONT><BR>(e)
	Superstar II		: <FONT FACE="Courier New, serif"><B>.log</B></FONT><BR>(f)
	Hemisphere		: <FONT FACE="Courier New, serif"><B>.bin<BR></B></FONT>(g)
	SkyTraq		: <FONT FACE="Courier New, serif"><B>.stq<BR></B></FONT>(h)
	Javad		: <FONT FACE="Courier New, serif"><B>.jps<BR></B></FONT>(i)
	BINEX		: <FONT FACE="Courier New, serif"><B>.bnx, .binex <BR></B></FONT>(j)
	RINEX		: <FONT FACE="Courier New, serif"><B>.obs,.*o,.nav,.*n,.*p,.*g,.*h,.*q,.*l</B></FONT></P>
</OL>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<OL START=4>
	<LI><P STYLE="margin-bottom: 0in">Input the output paths of RINEX
	OBS (observation data), RINEX NAV (GPS navigation messages), RINEX
	GNAV (GLONASS navigation messages), RINEX HNAV (GEO satellite
	navigation messages), RINEX QNAV (QZSS navigation messages), RINEX
	LNAV (Galileo navigation messages)  and SBAS Log files. Fill in the
	file path directly or select the file with the file selection dialog
	by pushing  ...  button. If you do not check the checkbox left, the
	file is not output. RINEX GNAV, HNAV, QNAV and LNAV are supported
	only in RINEX version 2. If selecting version 3 as the output RINEX,
	all navigation data are output to a combined (mixed) NAV type RINEX
	file. The output files can include keywords. The keywords are
	replaced by time, date or station ID. Push &quot;?&quot; button, to
	refer the keyword replacements in output files.<BR><BR>
	</P>
	<LI><P STYLE="margin-bottom: 0in">If you want to output the files to
	a directory, check &quot;Output Directory&quot; and input the output
	directory. The directory can be selected by pushing  ...  button. If
	the &quot;Output Directory&quot; is not checked, the files are
	output to the same directory of the input file. If the output
	directory is not exist, the directory is automatically created. Even
	in this case, the parent directory always must be exist. Otherwise,
	the directory creation is failed.</P>
</OL>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<OL START=6>
	<LI><P STYLE="margin-bottom: 0in">You can set the start time or end
	time optionally by checking and setting the &quot;Time Start (GPST)&quot;
	or &quot;Time End (GPST)&quot; field upper in the main window. You
	can also set the time interval option by checking and setting the
	field &quot;Interval&quot;. If you input &quot;Time Start&quot; and
	&quot;Time End&quot;, check &quot;Unit&quot; and input &quot;Time
	Unit&quot;, you can initiate multiple-session conversion. In this
	case, please include keywords to be replaced by date and time in the
	input file path and the output file paths. Note that RTKCONV does
	not confirm the overwrite if the output file exists in such a
	multi-session conversion case.</P>
</OL>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<OL START=7>
	<LI><P STYLE="margin-bottom: 0in">You can push  Options...  button
	to configure RINEX options. Set the options for RINEX headers,
	navigation systems, observation types or frequencies with &quot;Options&quot;
	dialog . If you check RINEX Name, the output file paths are
	compliant to the RINEX file name convention. Please input Station ID
	to complete the output file names for RINEX file name convention.
	The &quot;Option&quot; field is receiver-dependent options. Specify
	the options separated by spaces like &quot;<FONT FACE="Courier New, serif"><B>-EPHALL
	-GL1X</B></FONT>&quot;. For details, refer Appendix D.5 Receiver
	Dependent Input Option. For RINEX 3, you had better check &quot;Scan
	Obs Types&quot; to obtain effective OBS TYPES in input files. In
	this case, the input files are scanned to obtain available OBS TYPE
	list as the first conversion path and then RTKCONV outputs RINEX as
	the second conversion path. If &quot;Scan Obs Types&quot; unchecked,
	the OBS TYPES in output RINEX files are determined by the default
	OBS TYPES set depending on the input format and the &quot;Signal
	Mask&quot; settings described below.</P>
</OL>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><IMG SRC="manual_html_349211b6.png" ALIGN=BOTTOM WIDTH=350 HEIGHT=287 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in">Figure 3.6-2   Options
Dialog of RTKCONV</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><BR>
</P>
<OL START=9>
	<LI><P STYLE="margin-bottom: 0in">To set the mask of OBS TYPES to
	output to the observation file, use the &quot;Signal Mask&quot;
	dialog shown by pushing  Mask...  button in the &quot;Options&quot;
	dialog. You shall check signals to be output to RINEX observation
	file in the dialog. You shall uncheck signals not to output to the
	RINEX observation file. Note that the signals not in the default OBS
	TYPES set or not in input data are not output even if checked. Use  
	Set All    or   Unset All   button to select or deselect all
	signals. Refer Appendix D.3 for observation types or signal IDs in
	the input data and the output RINEX files.</P>
</OL>
<P ALIGN=LEFT STYLE="margin-left: 0.29in; margin-bottom: 0in"><BR>
</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><IMG SRC="manual_html_61ebd25c.png" ALIGN=BOTTOM WIDTH=330 HEIGHT=266 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in">Figure 3.6-3   Signal Mask
Dialog of RTKCONV Options</P>
<P STYLE="margin-left: 0.59in; margin-bottom: 0in"><BR>
</P>
<OL START=8>
	<LI><P STYLE="margin-bottom: 0in">Push  Convert  button to start
	converting the receiver raw data to RINEX and SBAS log files. If you
	want to stop the conversion on the way, push  Abort  button. The
	status is displayed in the message area lower center in the main
	window. The message <FONT FACE="Courier New, serif"><B>O=nnn </B></FONT>means
	the number of converted observation data (epochs). The message
	<FONT FACE="Courier New, serif"><B>N=nnn, G=nnn, H=nnn,</B></FONT>
	<FONT FACE="Courier New, serif"><B>Q=nnn, L=nnn, S=nnn </B></FONT>and
	<FONT FACE="Courier New, serif"><B>E=nnn</B></FONT> means the number
	of navigation messages (NAV, GNAV, HNAV, QNAV and LNAV), SBAS
	messages and errors, respectively.</P>
</OL>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<OL START=14>
	<LI><P STYLE="margin-bottom: 0in">After finishing the conversion,
	you can see the observation data plot by pushing  Plot...  button
	with RTKPLOT. Refer 3.7 Plot and View Solutions and Observation Data
	for details. You can also view the output file with Text Viewer by
	pushing 
	<IMG SRC="manual_html_7c708dac.png" ALIGN=BOTTOM WIDTH=15 HEIGHT=15 BORDER=0>
	button.</P>
</OL>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<OL START=15>
	<LI><P STYLE="margin-bottom: 0in">By pushing  Process...  button,
	you can execute RTKPOST_MKL AP to process the converted RINEX
	OBS/NAV files. Refer 3.4 Post-processing Analysis with RTKPOST for
	details.</P>
</OL>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<H2 CLASS="western" STYLE="page-break-before: always"><A NAME="__RefHeading__24389_755379278"></A><A NAME="_Toc352540058"></A><A NAME="_Toc240041970"></A><A NAME="_Toc239994136"></A><A NAME="_Toc239934876"></A><A NAME="_Toc239934763"></A>
3.7	View and Plot Solutions with RTKPLOT</H2>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in">RTKLIB contains the AP RTKPLOT to view
and plot the positionig solutions by RTKPOST and RTKNAVI with
graphical user interface. RTKPLOT also accepts general NMEA 0183
files or streams to generate the solution plot.</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<OL>
	<LI><P STYLE="margin-bottom: 0in">Execute the binary AP file
	<FONT FACE="Courier New, serif"><B>&lt;install
	dir&gt;\rtklib_&lt;ver&gt;\bin\rtkplot.exe</B></FONT>. You can see
	the main window of RTKPLOT. By pushing  Plot...  button or some
	buttons of RTKPOST and RTKCONV, RTKPLOT is also executed.</P>
</OL>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"> 
<IMG SRC="manual_html_45f4568.png" ALIGN=BOTTOM WIDTH=451 HEIGHT=381 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in">Figure 3.7-1   Main Window
of RTKPLOT</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><BR>
</P>
<OL START=2>
	<LI><P STYLE="margin-bottom: 0in">Execute the menu &quot;File&quot;
	- &quot; Open Solution 1&quot; and select the solution file with the
	file selection dialog. The input solution file can be RTKLIB
	solution format or NMEA-0183. If the file format is NMEA-0183, the
	file must contain at least NMEA GPRMC and GPGGA sentences. If the
	solution file is valid, the receiver ground track is plot in the
	window on the map. The color of the marks, lines and grid in the
	plot can be changed with the menu &quot;Edit&quot; - &quot;Options&quot;.
	The status bar at the bottom of the main window also shows the time
	range, the number of solution epochs (<FONT FACE="Courier New, serif"><B>N=nnnn</B></FONT>),
	the baseline length (<FONT FACE="Courier New, serif"><B>B=0.0-x.xkm</B></FONT>),
	the number and percentage of each quality solutions (<FONT FACE="Courier New, serif"><B>Q=1:nnn(pp%),
	2:nnn(pp%),...</B></FONT>). The quality flag Q and the marker color
	means: <FONT COLOR="#006600">1: Fixed</FONT>, <FONT COLOR="#ff9900">2:
	Float</FONT>, <FONT COLOR="#0000ff">4: DGPS</FONT>, <FONT COLOR="#ff0000">5:
	Single</FONT> (the colors are changeable with the plot options). To
	screen the marks by the quality flag Q, select the second pull down
	menu in the Tool Bar. By drag and drop of the solution file icon to
	the main window of RTKPLOT, you can also read and plot the solution
	file.</P>
</OL>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><IMG SRC="manual_html_6487e1ff.png" ALIGN=BOTTOM WIDTH=387 HEIGHT=326 BORDER=0>
<BR>Figure 3.7-2   GND TRK Plot by RTKPLOT</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><BR>
</P>
<OL START=3>
	<LI><P STYLE="margin-bottom: 0in">By dragging the mouse with the
	left button down on the plot, you can drag the map up, down, left
	and right .  You also change the scale of the map by dragging the
	mouse up or down with the right button or by rotating the scroll
	wheel of the mouse.</P>
</OL>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<OL START=4>
	<LI><P STYLE="margin-bottom: 0in">By selecting the plot type pull
	down menu right in Tool Bar, you can switch the plot to E/N/U
	components of receiver position (Position), E/N/U components of 
	receiver velocity (Velocity) or E/N/U components of receiver
	acceleration (Accel). You can drag the X/Y-axis with
	left-button-dragging and change the scale with right-button-dragging
	at the X/Y-axis area. You can hide or show the three plots by
	pushing  three buttons right of the plot type pull down menu. 
	</P>
</OL>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><IMG SRC="manual_html_m6f3bad37.png" ALIGN=BOTTOM WIDTH=386 HEIGHT=326 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in">Figure 3.7-3   POSITION
Plot by RTKPLOT</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><BR>
</P>
<OL START=5>
	<LI><P STYLE="margin-bottom: 0in">By selecting the plot type pull
	down menu, you can switch the plot to NSat/Age/Ratio (number of
	valid satellites, age of differential, ratio factor of ambiguity
	validation). If you set the &quot;Output Solution Status&quot;
	option to &quot;Residuals&quot;, you can show a residuals plot. You
	can switch the frequency by selecting L1/LC, L2 or L5. In the
	residuals plot mode, you can select a satellite with right pull down
	menu as well as all satellites. In the residuals plot of
	carrier-phases, the red lines indicate cycle slips and gray lines
	indicate parity unknown flags (That mean the half-cycle ambiguities
	in carrier-phase are not resolved).</P>
</OL>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><IMG SRC="manual_html_1fa1609a.png" ALIGN=BOTTOM WIDTH=386 HEIGHT=326 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in">Figure 3.7-4   RESIDUALS
Plot by RTKPLOT</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<OL START=6>
	<LI><P STYLE="margin-bottom: 0in">By pushing tool buttons in the
	Tool Bar, you can center the current position with 
	<IMG SRC="manual_html_m2ab2efa2.png" ALIGN=BOTTOM WIDTH=17 HEIGHT=15 BORDER=0>,
	adjust the scale of X-axis with 
	<IMG SRC="manual_html_m4649af6d.png" ALIGN=BOTTOM WIDTH=15 HEIGHT=14 BORDER=0>,
	adjust the scale of Y-axis with 
	<IMG SRC="manual_html_m4b4a57dd.png" ALIGN=BOTTOM WIDTH=12 HEIGHT=14 BORDER=0>,
	display the current position as a large mark with 
	<IMG SRC="manual_html_m345337a7.png" ALIGN=BOTTOM WIDTH=16 HEIGHT=15 BORDER=0>,
	 fix the current track position at the horizontal center with 
	<IMG SRC="manual_html_6a22ee20.png" ALIGN=BOTTOM WIDTH=15 HEIGHT=15 BORDER=0>
	, fix the current track position at the vertical center with 
	<IMG SRC="manual_html_m404c5be4.png" ALIGN=BOTTOM WIDTH=15 HEIGHT=16 BORDER=0>,
	start animation with 
	<IMG SRC="manual_html_156685d3.png" ALIGN=BOTTOM WIDTH=13 HEIGHT=13 BORDER=0>
	and stop animation with 
	<IMG SRC="manual_html_me7f8aee.png" ALIGN=BOTTOM WIDTH=14 HEIGHT=14 BORDER=0>.
	You can also slide &quot;Time Scroll Bar&quot; to change the current
	epoch. To clear read data, execute the menu &quot;File&quot; -
	&quot;Clear&quot; or push 
	<IMG SRC="manual_html_m3311624e.png" ALIGN=BOTTOM WIDTH=15 HEIGHT=16 BORDER=0>
	button in the Tool Bar. To reload the solution file(s), execute the
	menu &quot;File&quot; - &quot;Reload&quot; or push 
	<IMG SRC="manual_html_7c51276d.png" ALIGN=BOTTOM WIDTH=17 HEIGHT=14 BORDER=0>
	button in the Tool Bar.</P>
</OL>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<OL START=7>
	<LI><P STYLE="margin-bottom: 0in">By executing the menu &quot;File&quot;
	- &quot;Open Map Image&quot;, you can read a JPEG image and draw the
	map image on the background of the plot in case of the &quot;Gnd
	Trk&quot; plot type. The image can be enabled or disabled by pushing
		<IMG SRC="manual_html_36d9202e.png" ALIGN=BOTTOM WIDTH=15 HEIGHT=16 BORDER=0>
	button in the Tool Bar.</P>
</OL>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><IMG SRC="manual_html_m7f9e8964.png" ALIGN=BOTTOM WIDTH=386 HEIGHT=326 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in">Figure 3.7-5   Map Image
Overlay by RTKPLOT</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<OL START=8>
	<LI><P STYLE="margin-bottom: 0in"> To adjust the position in the map
	image, execute the menu &quot;Edit&quot; - &quot;Map Image&quot; and
	input latitude and longitude of the image-center, image-scale along
	X or Y-axis in &quot;Map Image&quot; dialog. If you finish it, push 
	Save Tag  button to save the adjustment information to an
	image-tag-file. The path of the image-tag-file is the original map
	image file path + <FONT FACE="Courier New, serif"><B>.tag.</B></FONT>
	If the image-tag-file already exists, it is automatically read with
	the map image itself. The current version does not support rotation
	of the map image. Please select the map image in which the north
	direction is properly aligned to the upper direction. For example,
	you can get a JPEG image by the menu &quot;File&quot; - &quot;Save&quot;
	of Google Earth. To fix north to upper,  push &quot;N&quot; button
	in Google Earth. To avoid the distortion of the map image, set the
	coordinates origin inside of or near the map image.</P>
</OL>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><IMG SRC="manual_html_m20f9626e.png" ALIGN=BOTTOM WIDTH=286 HEIGHT=124 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in">Figure 3.7-6   Map Image
Options Dialog of RTKPLOT</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><BR>
</P>
<OL START=9>
	<LI><P STYLE="margin-bottom: 0in">In version 2.4.2, Google Earth
	View and Google Map View for RTKPLOT are added to plot the solution
	on Google Earth or Google Map. To open Google Earth View or Google
	Map View, execute the menu View - Google Earth View... or View -
	Google Map View of RTKPLOT after the solution read. The toolbar
	buttons 
	<IMG SRC="manual_html_1aa13a48.png" ALIGN=BOTTOM WIDTH=13 HEIGHT=13 BORDER=0>
	 or 
	<IMG SRC="manual_html_3ae47029.png" ALIGN=BOTTOM WIDTH=13 HEIGHT=13 BORDER=0>
	can also be used to show these views. Notes that the Internet
	connection is always necessary to use these views based on services
	provided by Google.</P>
</OL>
<P STYLE="margin-left: 0.29in; margin-bottom: 0in"><BR>
</P>
<OL START=10>
	<LI><P STYLE="margin-bottom: 0in">In the Google Earth View, the
	toolbar buttons can be used to show/hide navigation control,
	show/hide Lat/Lon grid, show/hide scale legend, show/hide overview
	map, show/hide status bar, enable/disable layers (terrain, loads,
	buildings and borders), switch objective/perspective views, zoom
	up/out, rotate left/right and fix north/heading up. If the toolbar
	button &quot;show track point&quot; button on RTKPLOT main window is
	down, the track point position is also shown in the Google Earth
	View as a yellow (solution 1) or red (solution 2) marker. The
	positions of markers are linked to the marker positions in RTKPLOT
	main window. In this case, the marker position can be fixed to the
	center of the Google Earth View by pushing &quot;Fix Track Center&quot;
	toolbar button. To enable altitude information of the track point,
	push &quot;Enable Altitude&quot; toolbar button in the Google Earth
	View.</P>
</OL>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><IMG SRC="manual_html_m5ddbfb9e.png" ALIGN=BOTTOM WIDTH=260 HEIGHT=272 BORDER=0><IMG SRC="manual_html_6b2a8745.png" ALIGN=BOTTOM WIDTH=260 HEIGHT=272 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in">Figure 3.7-7   Google
Earth View of RTKPLOT</P>
<P ALIGN=CENTER STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<OL START=11>
	<LI><P STYLE="margin-bottom: 0in">In the Google Map View, the only a
	toolbar button to fix the track point center as same as the Google
	Earth View. Other operations for the Google Map View, use the
	controls in the Google Map View.</P>
</OL>
<P STYLE="margin-left: 0.29in; margin-bottom: 0in"><BR>
</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><IMG SRC="manual_html_42f03b1f.png" ALIGN=BOTTOM WIDTH=260 HEIGHT=272 BORDER=0><IMG SRC="manual_html_2bc8aec3.png" ALIGN=BOTTOM WIDTH=260 HEIGHT=272 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in">Figure 3.7-8   Google Map
View of RTKPLOT</P>
<P STYLE="margin-left: 0.29in; margin-bottom: 0in"><BR>
</P>
<OL START=12>
	<LI><P ALIGN=LEFT STYLE="margin-bottom: 0in">By executing the menu
	&quot;Edit&quot; - &quot;Waypoints...&quot;, you can see the
	&quot;Waypoints&quot; dialog.  With the dialog, you can load, save,
	add and delete the way-points as the list form. By pushing  Add 
	button and editing the point name, the current receiver position can
	be added to the way-point list. The positions of the waypoints are
	shown on the &quot;Gnd Trk&quot; plot when 
	<IMG SRC="manual_html_m1401e127.png" ALIGN=BOTTOM WIDTH=13 HEIGHT=13 BORDER=0>
	 button down.</P>
</OL>
<P ALIGN=LEFT STYLE="margin-left: 0.29in; margin-bottom: 0in"><BR>
</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><IMG SRC="manual_html_m74daa98b.png" ALIGN=BOTTOM WIDTH=302 HEIGHT=204 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in">Figure 3.7-9   Waypoints
Dialog of RTKPLOT</P>
<P ALIGN=LEFT STYLE="margin-left: 0.29in; margin-bottom: 0in"><BR>
</P>
<OL START=13>
	<LI><P ALIGN=LEFT STYLE="margin-bottom: 0in">To plot multiple
	solution file, execute the menu &quot;File&quot; - &quot;Open
	Solutions-2&quot; and select file with the file selection dialog.
	You can switch the plot on/off of the solution 1 and 2 with   1    2
	  buttons in Tool Bar. To Plot the difference of the solution 1 and
	the solution 2, push  1-2  button in Tool Bar.</P>
</OL>
<P ALIGN=LEFT STYLE="margin-left: 0.29in; margin-bottom: 0in"><BR>
</P>
<OL START=14>
	<LI><P ALIGN=LEFT STYLE="margin-bottom: 0in">To set the time range
	and time interval of the solutions, execute the menu &quot;Edit&quot;
	- &quot;Time Span/Interval&quot; and check and set the Time Start,
	Time End and Interval field in &quot;Time Span/Interval&quot;
	dialog.</P>
</OL>
<P ALIGN=LEFT STYLE="margin-left: 0.29in; margin-bottom: 0in"><BR>
</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><IMG SRC="manual_html_m1b8e2ebb.png" ALIGN=BOTTOM WIDTH=244 HEIGHT=122 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in">Figure 3.7-10   Time
Span/Interval Dialog of RTKPLOT</P>
<P ALIGN=LEFT STYLE="margin-left: 0.29in; margin-bottom: 0in"><BR>
</P>
<OL START=15>
	<LI><P ALIGN=LEFT STYLE="margin-bottom: 0in">By Executing the menu
	&quot;Edit&quot; - &quot;Solution Source&quot;, you can view the
	source of solutions as the text form.</P>
</OL>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><IMG SRC="manual_html_6cae05a5.png" ALIGN=BOTTOM WIDTH=448 HEIGHT=317 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in">Figure 3.7-11   Solution
Source View of RTKPLOT</P>
<P ALIGN=LEFT STYLE="margin-left: 0.29in; margin-bottom: 0in"><BR>
</P>
<OL START=16>
	<LI><P ALIGN=LEFT STYLE="margin-bottom: 0in">To plot solutions in
	real-time, execute the menu &quot;File&quot;-&quot;Connection
	Settings&quot; and set solution parameters in &quot;Connection
	Setting&quot; dialog. You can select Stream Type, Stream Option
	(Opt), Stream Commands (Cmd), Solution Format, Time Format, Lat/Lon
	Format and Field Sep for both of solution-1 and solution-2. After
	setting the connection parameters, execute the menu &quot;File&quot;-&quot;Connect&quot;
	or push 
	<IMG SRC="manual_html_5ea3dcac.png" ALIGN=BOTTOM WIDTH=15 HEIGHT=15 BORDER=0>
	button in Tool Bar. To disconnect the external device, execute menu
	&quot;File&quot;-&quot;Disconnect&quot; or push connect button
	again. For example, if selecting serial as Stream Type and NMEA0183
	as Solution Format, you can monitor external receiver's NMEA output
	in the RTKPLOT window. 
	</P>
</OL>
<P ALIGN=LEFT STYLE="margin-left: 0.29in; margin-bottom: 0in"><BR>
</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><IMG SRC="manual_html_53304a07.png" ALIGN=BOTTOM WIDTH=239 HEIGHT=156 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in">Figure 3.7-12   Connection
Settings Dialog of RTKPLOT</P>
<P ALIGN=LEFT STYLE="margin-left: 0.29in; margin-bottom: 0in"><BR>
</P>
<OL START=17>
	<LI><P ALIGN=LEFT STYLE="margin-bottom: 0in">By pushing   Plot...   
	button of RTKNAVI, RTKPLOT automatically runs and connects to the
	monitor port of RTKNAVI. If you want to connect to RTKNAVI executed
	on the remote PC, configure the connection setting in the Connection
	Setting dialog like TCP Client as Stream Type, IP address of the
	remote PC and port number of monitor port of RTKNAVI and connect to
	the remote RTKNAVI. In this case, multiple client connections are
	allowed from multiple PCs running RTLPLOTs.</P>
</OL>
<P ALIGN=LEFT STYLE="margin-left: 0.29in; margin-bottom: 0in"><BR>
</P>
<OL START=18>
	<LI><P ALIGN=LEFT STYLE="margin-bottom: 0in">To configure the
	plotting options for RTKPLOT, execute the menu &#698;Edit&#698; &#8208;
	&#698;Options...&#698; and set the options with the following
	&#698;Options&#698; dialog.</P>
</OL>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><IMG SRC="manual_html_m666d8dd7.png" ALIGN=BOTTOM WIDTH=442 HEIGHT=337 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in">Figure 3.7-13   Options
Dialog of RTKPLOT</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<TABLE WIDTH=570 BORDER=1 BORDERCOLOR="#00000a" CELLPADDING=7 CELLSPACING=1 FRAME=HSIDES RULES=ROWS>
	<COL WIDTH=99>
	<COL WIDTH=335>
	<COL WIDTH=91>
	<THEAD>
		<TR>
			<TD WIDTH=99 HEIGHT=7>
				<P CLASS="western" ALIGN=CENTER>Item</P>
			</TD>
			<TD WIDTH=335>
				<P CLASS="western" ALIGN=CENTER>Descriptions</P>
			</TD>
			<TD WIDTH=91>
				<P CLASS="western" ALIGN=CENTER>Notes</P>
			</TD>
		</TR>
	</THEAD>
	<TBODY>
		<TR VALIGN=TOP>
			<TD WIDTH=99>
				<P CLASS="western">Time Format</P>
			</TD>
			<TD WIDTH=335>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">Select
				time format.</P>
				<P CLASS="western" ALIGN=LEFT>(wwww/ssss, h:m:s GPST, h:m:s UTC
				or h:m:s LT).</P>
			</TD>
			<TD WIDTH=91>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=99>
				<P CLASS="western">Lat/Lon Format</P>
			</TD>
			<TD WIDTH=335>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">Select
				latitude and longitude format.</P>
				<P CLASS="western" ALIGN=LEFT>(ddd.ddddd or ddd mm ss.ss)</P>
			</TD>
			<TD WIDTH=91>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=99>
				<P CLASS="western">Show Statistics</P>
			</TD>
			<TD WIDTH=335>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">Set
				whether statistics are shown or not.</P>
				<P CLASS="western" ALIGN=LEFT><BR>
				</P>
			</TD>
			<TD WIDTH=91>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=99>
				<P CLASS="western">Cycle-Slip</P>
			</TD>
			<TD WIDTH=335>
				<P CLASS="western" ALIGN=LEFT>Set whether cycle-slip position is
				shown or not in the satellite visibility plot. If &quot;LG Jump&quot;
				selected, dual frequency geometry free LC (linear combination) is
				used to detect cycle-slips.   In the case of &quot;LLI Flag&quot;,
				LLI (loss-off-lock indicator) in RINEX observation data is used.
				Cycle-slips are shown as red vertical lines in the Satellite
				Visibility plot.</P>
			</TD>
			<TD WIDTH=91>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=99>
				<P CLASS="western">Parity Unknown</P>
			</TD>
			<TD WIDTH=335>
				<P CLASS="western" ALIGN=LEFT>Set whether parity  unknown status
				is shown or not in the satellite visibility plot. Parity unknown
				epochs are shown as gray vertical lines in the satellite
				visibility plot.</P>
			</TD>
			<TD WIDTH=91>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=99>
				<P CLASS="western">Ephemeris</P>
			</TD>
			<TD WIDTH=335>
				<P CLASS="western" ALIGN=LEFT>Set whether ephemeris status is
				shown or not in the satellite visibility plot. Ephemerides are
				shown as the grey line under the observation data. Gray dots mean
				the Toe (time of ephemeris). Red ephemeris lines mean the
				satellite unhealthy.</P>
			</TD>
			<TD WIDTH=91>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=99>
				<P CLASS="western">Elevation Mask</P>
			</TD>
			<TD WIDTH=335>
				<P CLASS="western" ALIGN=LEFT>Set the elevation mask angle (deg)
				for the satellite visibility plot. The elevation mask is also
				used for DOP/NSat plot.</P>
			</TD>
			<TD WIDTH=91>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=99>
				<P CLASS="western" STYLE="margin-bottom: 0in">Elevation Mask</P>
				<P CLASS="western">Pattern</P>
			</TD>
			<TD WIDTH=335>
				<P CLASS="western" ALIGN=LEFT>Set whether elevation mask pattern
				is used or not.</P>
			</TD>
			<TD WIDTH=91>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=99>
				<P CLASS="western">Hide Low Satellite</P>
			</TD>
			<TD WIDTH=335>
				<P CLASS="western" ALIGN=LEFT>Set whether low elevation
				satellites under the elevation mask and the elevation mask
				pattern are shown or not.</P>
			</TD>
			<TD WIDTH=91>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=99>
				<P CLASS="western">Maximum DOP</P>
			</TD>
			<TD WIDTH=335>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">Set the
				y-axis limit of DOP/NSat plot.</P>
				<P CLASS="western" ALIGN=LEFT><BR>
				</P>
			</TD>
			<TD WIDTH=91>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=99>
				<P CLASS="western">Receiver Position</P>
			</TD>
			<TD WIDTH=335>
				<P CLASS="western" ALIGN=LEFT>Set the receiver position for the
				satellite visibility plot or skyplot. &quot;Single Solution&quot;
				uses single-point results as receiver positions by using
				observation and navigation data. For moving receivers, you shall
				set it. &quot;Lat/Lon/Hgt&quot; uses latitude, longitude and
				height for static receivers specified as the following
				Lat/Lon/Hgt fields. &quot;RINEX Header&quot; uses &quot;APPROX
				POSITION XYZ&quot; in RINEX observation data header as the
				receiver position.</P>
			</TD>
			<TD WIDTH=91>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=99>
				<P CLASS="western">Satellite System</P>
			</TD>
			<TD WIDTH=335>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">Check
				selected navigation systems for plots.</P>
				<P CLASS="western" ALIGN=LEFT><BR>
				</P>
			</TD>
			<TD WIDTH=91>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=99>
				<P CLASS="western">Excluded Sats</P>
			</TD>
			<TD WIDTH=335>
				<P CLASS="western" ALIGN=LEFT>Set excluded satellites. Fill in
				the satellite number or ID separated by spaces.</P>
			</TD>
			<TD WIDTH=91>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=99>
				<P CLASS="western">Error Bar/Circle</P>
			</TD>
			<TD WIDTH=335>
				<P CLASS="western" ALIGN=LEFT>Set whether error bar or error
				circle is shown or not in solution display. You can select
				&quot;Bar/Circle&quot; or &quot;Dots&quot; as the format.</P>
			</TD>
			<TD WIDTH=91>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=99>
				<P CLASS="western">Direction Arrow</P>
			</TD>
			<TD WIDTH=335>
				<P CLASS="western" ALIGN=LEFT>Set whether direction arrow and
				velocity arrow are shown or not in the solution ground track
				plot.</P>
			</TD>
			<TD WIDTH=91>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=99>
				<P CLASS="western">Graph Label</P>
			</TD>
			<TD WIDTH=335>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">Set
				whether graph labels are shown or not in solution display.</P>
				<P CLASS="western" ALIGN=LEFT><BR>
				</P>
			</TD>
			<TD WIDTH=91>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=99>
				<P CLASS="western">Grid/Grid Label</P>
			</TD>
			<TD WIDTH=335>
				<P CLASS="western" ALIGN=LEFT>Set whether grid and grid labels
				are shown or not in solution display. Set it to &quot;Circles&quot;
				or &quot;Circles/Label&quot; for circular grids.</P>
			</TD>
			<TD WIDTH=91>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=99>
				<P CLASS="western">Compass</P>
			</TD>
			<TD WIDTH=335>
				<P CLASS="western" ALIGN=LEFT>Set whether compass is shown or not
				in the solution ground track plot.</P>
			</TD>
			<TD WIDTH=91>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=99>
				<P CLASS="western">Scale</P>
			</TD>
			<TD WIDTH=335>
				<P CLASS="western" ALIGN=LEFT>Set whether scale is shown or not
				in the solution ground track plot.</P>
			</TD>
			<TD WIDTH=91>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=99>
				<P CLASS="western">Auto Fit</P>
			</TD>
			<TD WIDTH=335>
				<P CLASS="western" ALIGN=LEFT>Set whether scale is adjusted
				automatically or not for solution plots.</P>
			</TD>
			<TD WIDTH=91>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=99>
				<P CLASS="western">Y-Range (+/-)</P>
			</TD>
			<TD WIDTH=335>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">Set the
				range of Y-axis in solution plots.</P>
				<P CLASS="western" ALIGN=LEFT><BR>
				</P>
			</TD>
			<TD WIDTH=91>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=99>
				<P CLASS="western">RT Buffer Size</P>
			</TD>
			<TD WIDTH=335>
				<P CLASS="western" ALIGN=LEFT>Set the buffer size for real-time
				solution plots in epochs. The older solutions over the buffer
				size are deleted for real-time plots.</P>
			</TD>
			<TD WIDTH=91>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=99>
				<P CLASS="western">Coordinate Origin</P>
			</TD>
			<TD WIDTH=335>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">Select
				the origin position of solution display as follows.</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">- Start
				Pos: the first solution position</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">- End
				Pos: the last solution position</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">-
				Average Pos: the average of all solution positions</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">- Linear
				Fit Pos: based on the linearly fitted positions</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">- Base
				Station: the base station position.</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">-
				Lat/Lon/Hgt: latitude, longitude and height specified</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">- Auto
				Input: auto position as follows</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">-
				Waypoint 1-10: a waypoint position</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><BR>
				</P>
				<P CLASS="western" ALIGN=LEFT>If you select &quot;Lat/Lon/Height&quot;,
				you have to input latitude, longitude and ellipsoidal height in
				the text fields below for the origin. If selecting &quot;Auto
				Input&quot;, receiver ID is assumed as the 4-charactors of the
				solution file name head and the position is read from the
				position file. The position file can be selected by pushing ...
				button and pushing &quot;Load&quot; button in the position list
				dialog.</P>
			</TD>
			<TD WIDTH=91>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=99>
				<P CLASS="western" STYLE="margin-bottom: 0in">Mark Color 1</P>
				<P CLASS="western">(1-6)</P>
			</TD>
			<TD WIDTH=335>
				<P CLASS="western" ALIGN=LEFT>Set the mark colors for solution
				No. 1 or observation data in plots. Click color panel right and
				select color with color selection dialog.</P>
			</TD>
			<TD WIDTH=91>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=99>
				<P CLASS="western" STYLE="margin-bottom: 0in">Mark Color 2</P>
				<P CLASS="western">(1-6)</P>
			</TD>
			<TD WIDTH=335>
				<P CLASS="western" ALIGN=LEFT>Set the mark colors for solution
				No. 2 in plots.</P>
			</TD>
			<TD WIDTH=91>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=99>
				<P CLASS="western">Line Color</P>
			</TD>
			<TD WIDTH=335>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">Set the
				line color in plots.</P>
				<P CLASS="western" ALIGN=LEFT><BR>
				</P>
			</TD>
			<TD WIDTH=91>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=99>
				<P CLASS="western">Text Color</P>
			</TD>
			<TD WIDTH=335>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">Set the
				text color in plots.</P>
				<P CLASS="western" ALIGN=LEFT><BR>
				</P>
			</TD>
			<TD WIDTH=91>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=99>
				<P CLASS="western">Grid Color</P>
			</TD>
			<TD WIDTH=335>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">Set the
				grid color in plots.</P>
				<P CLASS="western" ALIGN=LEFT><BR>
				</P>
			</TD>
			<TD WIDTH=91>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=99>
				<P CLASS="western">Background Color</P>
			</TD>
			<TD WIDTH=335>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">Set the
				background color in plots.</P>
				<P CLASS="western" ALIGN=LEFT><BR>
				</P>
			</TD>
			<TD WIDTH=91>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=99>
				<P CLASS="western">Plot Style</P>
			</TD>
			<TD WIDTH=335>
				<P CLASS="western" ALIGN=LEFT>Select the plot style in plots. To
				delete all of markers and lines except for the track point mark,
				set it &quot;None&quot;.</P>
			</TD>
			<TD WIDTH=91>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=99>
				<P CLASS="western">Mark Size</P>
			</TD>
			<TD WIDTH=335>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">Set the
				mark size in plots.</P>
				<P CLASS="western" ALIGN=LEFT><BR>
				</P>
			</TD>
			<TD WIDTH=91>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=99>
				<P CLASS="western">Font</P>
			</TD>
			<TD WIDTH=335>
				<P CLASS="western" ALIGN=LEFT>Select the font in plots. Push ...
				button and select the font with the font selection dialog.</P>
			</TD>
			<TD WIDTH=91>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=99>
				<P CLASS="western">Animation Interval</P>
			</TD>
			<TD WIDTH=335>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">Set the
				animation interval for solution or observation data</P>
				<P CLASS="western" ALIGN=LEFT>plots.</P>
			</TD>
			<TD WIDTH=91>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=99>
				<P CLASS="western">Update Cycle (ms)</P>
			</TD>
			<TD WIDTH=335>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">Set the
				plot update cycle time in ms for real-time plots</P>
				<P CLASS="western" ALIGN=LEFT><BR>
				</P>
			</TD>
			<TD WIDTH=91>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=99>
				<P CLASS="western">Lat/Lon/Hgt</P>
			</TD>
			<TD WIDTH=335>
				<P CLASS="western" ALIGN=LEFT>Set latitude, longitude and height
				for the origin. Fill in the values directly or push ... button
				and select a station position.</P>
			</TD>
			<TD WIDTH=91>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=99>
				<P CLASS="western">QC Command</P>
			</TD>
			<TD WIDTH=335>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">Set QC
				command and its options for observation data.</P>
				<P CLASS="western" ALIGN=LEFT>As default, TEQC QC mode options
				are set. The command is used for executing the menu &quot;Edit&quot;
				- &quot;Obs Data QC...&quot;. The command must be in the command
				search path or in the directory for the RTKLIB executable files.</P>
			</TD>
			<TD WIDTH=91>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=99>
				<P CLASS="western">RINEX Opt</P>
			</TD>
			<TD WIDTH=335>
				<P CLASS="western" ALIGN=LEFT>Set RINEX read options. For RINEX
				read options, refer <FONT FACE="Courier New, serif"><B>&lt;install
				dir&gt;\rtklib_&lt;ver&gt;\src\rinex.c</B></FONT> for details.</P>
			</TD>
			<TD WIDTH=91>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=99>
				<P CLASS="western">TLE Data</P>
			</TD>
			<TD WIDTH=335>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">Specify
				NORAD TLE satellite orbit element data file. The TLE data are
				used to compute satellite positions for the skyplot if the
				satellite ephemeris unavailable. Both of two line format or three
				line format of TLE data can be used. A sample TLE data can be
				found at:</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>&lt;iinstall
				dir&gt;\rtklib_&lt;ver&gt;\data\</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT>    <FONT FACE="Courier New, serif"><B>catalbe_2l_2013_01_09_pm.txt</B></FONT>.</P>
			</TD>
			<TD WIDTH=91>
				<P CLASS="western" STYLE="margin-bottom: 0in">See also</P>
				<P CLASS="western" STYLE="margin-bottom: 0in">RTKNAVI</P>
				<P CLASS="western">Options dialog</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=99>
				<P CLASS="western">Sat No</P>
			</TD>
			<TD WIDTH=335>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in">Specify
				the satellite number file which is to connect GNSS satellite/PRN
				numbers and TLE satellite catalog numbers in NORAD TLE data file.
				A sample satellite number file can be found at</P>
				<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>&lt;install
				dir&gt;\rtklib_&lt;ver&gt;\data\</B></FONT></P>
				<P CLASS="western" ALIGN=LEFT>    <FONT FACE="Courier New, serif"><B>TLE_GNSS_SATNO.txt</B></FONT>.</P>
			</TD>
			<TD WIDTH=91>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
	</TBODY>
</TABLE>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<OL START=19>
	<LI><P STYLE="margin-bottom: 0in">The following menus are provided
	in RTKPLOT. Some menus can be executed by pushing button on the Tool
	Bar.<BR><BR>
	</P>
</OL>
<TABLE WIDTH=570 BORDER=1 BORDERCOLOR="#00000a" CELLPADDING=7 CELLSPACING=1 FRAME=HSIDES RULES=ROWS>
	<COL WIDTH=33>
	<COL WIDTH=117>
	<COL WIDTH=33>
	<COL WIDTH=261>
	<COL WIDTH=50>
	<THEAD>
		<TR>
			<TD WIDTH=33 HEIGHT=6>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=117>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Menu</P>
			</TD>
			<TD WIDTH=33>
				<P ALIGN=JUSTIFY STYLE="margin-bottom: 0in; widows: 0; orphans: 0">
				Tool</P>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Bar</P>
			</TD>
			<TD WIDTH=261>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Description</P>
			</TD>
			<TD WIDTH=50>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Notes</P>
			</TD>
		</TR>
	</THEAD>
	<TBODY>
		<TR>
			<TD ROWSPAN=18 WIDTH=33 HEIGHT=17>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">File</P>
			</TD>
			<TD WIDTH=117>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Open Solution-1...</P>
			</TD>
			<TD WIDTH=33>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><IMG SRC="manual_html_1267d7ca.png" ALIGN=BOTTOM WIDTH=13 HEIGHT=13 BORDER=0>*</P>
			</TD>
			<TD WIDTH=261>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Open solution data
				No. 1.</P>
			</TD>
			<TD WIDTH=50>
				<P ALIGN=JUSTIFY STYLE="margin-bottom: 0in; widows: 0; orphans: 0">
				* double</P>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">  click</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Open Solution-2...</P>
			</TD>
			<TD WIDTH=33>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><IMG SRC="manual_html_1d476d9b.png" ALIGN=BOTTOM WIDTH=13 HEIGHT=13 BORDER=0>*</P>
			</TD>
			<TD WIDTH=261>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Open solution data
				No. 2.</P>
			</TD>
			<TD WIDTH=50>
				<P ALIGN=JUSTIFY STYLE="margin-bottom: 0in; widows: 0; orphans: 0">
				* double</P>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">  click</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Open Map Image...</P>
			</TD>
			<TD WIDTH=33>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">-</P>
			</TD>
			<TD WIDTH=261>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Open map image
				data for the solution plot.</P>
			</TD>
			<TD WIDTH=50>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Open Map Path...</P>
			</TD>
			<TD WIDTH=33>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">-</P>
			</TD>
			<TD WIDTH=261>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Open map path data
				for the solution plot.</P>
			</TD>
			<TD WIDTH=50>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Browse Solution</P>
			</TD>
			<TD WIDTH=33>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">-</P>
			</TD>
			<TD WIDTH=261>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Show &quot;Solution
				Browser&quot; window and browse solution data.</P>
			</TD>
			<TD WIDTH=50>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Open Obs Data...</P>
			</TD>
			<TD WIDTH=33>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">-</P>
			</TD>
			<TD WIDTH=261>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Open observation
				data. Navigation data are also open automatically.</P>
			</TD>
			<TD WIDTH=50>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Open Nav Data...</P>
			</TD>
			<TD WIDTH=33>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">-</P>
			</TD>
			<TD WIDTH=261>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Open navigation
				data manually.</P>
			</TD>
			<TD WIDTH=50>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Open Elev Mask...</P>
			</TD>
			<TD WIDTH=33>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">-</P>
			</TD>
			<TD WIDTH=261>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Open elevation
				mask data.</P>
			</TD>
			<TD WIDTH=50>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Visibility
				Analysis...</P>
			</TD>
			<TD WIDTH=33>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">-</P>
			</TD>
			<TD WIDTH=261>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Execute satellite
				visibility analysis.</P>
			</TD>
			<TD WIDTH=50>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Save Image...</P>
			</TD>
			<TD WIDTH=33>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">-</P>
			</TD>
			<TD WIDTH=261>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Save the image of
				the plot to an image file.</P>
			</TD>
			<TD WIDTH=50>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Save # of
				Sats/DOP...</P>
			</TD>
			<TD WIDTH=33>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">-</P>
			</TD>
			<TD WIDTH=261>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Save the number of
				satellites and DOP to an text file.</P>
			</TD>
			<TD WIDTH=50>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Save SNR,MP and
				AZ/EL..</P>
			</TD>
			<TD WIDTH=33>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">-</P>
			</TD>
			<TD WIDTH=261>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Save the SNR,
				multipath and azimuth/elevation data to an text file.</P>
			</TD>
			<TD WIDTH=50>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Connect...</P>
			</TD>
			<TD WIDTH=33>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><IMG SRC="manual_html_m30894ad1.png" ALIGN=BOTTOM WIDTH=13 HEIGHT=13 BORDER=0></P>
			</TD>
			<TD WIDTH=261>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Connect to
				external real-time solution streams.</P>
			</TD>
			<TD WIDTH=50>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Disconnect...</P>
			</TD>
			<TD WIDTH=33>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><IMG SRC="manual_html_m4f3c8851.png" ALIGN=BOTTOM WIDTH=14 HEIGHT=13 BORDER=0></P>
			</TD>
			<TD WIDTH=261>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Disconnect the
				connection.</P>
			</TD>
			<TD WIDTH=50>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Connection
				Settings...</P>
			</TD>
			<TD WIDTH=33>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">-</P>
			</TD>
			<TD WIDTH=261>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Show the
				&quot;Connection Setting&quot; dialog to configure the connection
				options.</P>
			</TD>
			<TD WIDTH=50>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Reload</P>
			</TD>
			<TD WIDTH=33>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><IMG SRC="manual_html_m6f7b807b.png" ALIGN=BOTTOM WIDTH=13 HEIGHT=13 BORDER=0></P>
			</TD>
			<TD WIDTH=261>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Reload solution,
				observation and navigation data.</P>
			</TD>
			<TD WIDTH=50>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Clear</P>
			</TD>
			<TD WIDTH=33>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><IMG SRC="manual_html_7e106c7.png" ALIGN=BOTTOM WIDTH=13 HEIGHT=13 BORDER=0></P>
			</TD>
			<TD WIDTH=261>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Clear solution,
				observation and navigation data.</P>
			</TD>
			<TD WIDTH=50>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Exit</P>
			</TD>
			<TD WIDTH=33>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">-</P>
			</TD>
			<TD WIDTH=261>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Close and exit
				RTKPLOT.</P>
			</TD>
			<TD WIDTH=50>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD ROWSPAN=8 WIDTH=33 HEIGHT=17>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Edit</P>
			</TD>
			<TD WIDTH=117>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Time
				Span/Interval...</P>
			</TD>
			<TD WIDTH=33>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">-</P>
			</TD>
			<TD WIDTH=261>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Set the &quot;Time
				Span/Interval&quot; dialog to set time span and time interval.</P>
			</TD>
			<TD WIDTH=50>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Map Image...</P>
			</TD>
			<TD WIDTH=33>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">-</P>
			</TD>
			<TD WIDTH=261>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Show the &quot;Map
				Image&quot; dialog to configure the size, position and scale of
				the image data.</P>
			</TD>
			<TD WIDTH=50>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Waypoints...</P>
			</TD>
			<TD WIDTH=33>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">-</P>
			</TD>
			<TD WIDTH=261>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Show the
				&quot;Waypoint&quot; dialog to add or modify the waypoints.</P>
			</TD>
			<TD WIDTH=50>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Solution Source...</P>
			</TD>
			<TD WIDTH=33>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">-</P>
			</TD>
			<TD WIDTH=261>
				<P ALIGN=JUSTIFY STYLE="margin-bottom: 0in; widows: 0; orphans: 0">
				Show the source of the solution data by Text</P>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Viewer.</P>
			</TD>
			<TD WIDTH=50>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Obs Data Source...</P>
			</TD>
			<TD WIDTH=33>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">-</P>
			</TD>
			<TD WIDTH=261>
				<P ALIGN=JUSTIFY STYLE="margin-bottom: 0in; widows: 0; orphans: 0">
				Show the source of the observation data by Text</P>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Viewer.</P>
			</TD>
			<TD WIDTH=50>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Obs Data QC...</P>
			</TD>
			<TD WIDTH=33>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">-</P>
			</TD>
			<TD WIDTH=261>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Execute QC of the
				observation data and show the results by Text Viewer.</P>
			</TD>
			<TD WIDTH=50>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Copy To Clipboard</P>
			</TD>
			<TD WIDTH=33>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">-</P>
			</TD>
			<TD WIDTH=261>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Copy the image of
				the plot to Clipboard.</P>
			</TD>
			<TD WIDTH=50>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Options</P>
			</TD>
			<TD WIDTH=33>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><IMG SRC="manual_html_3d5cb20e.png" ALIGN=BOTTOM WIDTH=13 HEIGHT=13 BORDER=0></P>
			</TD>
			<TD WIDTH=261>
				<P ALIGN=JUSTIFY STYLE="margin-bottom: 0in; widows: 0; orphans: 0">
				Show the &quot;Options&quot; dialog to configure plot</P>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">options.</P>
			</TD>
			<TD WIDTH=50>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD ROWSPAN=17 WIDTH=33 HEIGHT=17>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">View</P>
			</TD>
			<TD WIDTH=117>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Show Tool Bar</P>
			</TD>
			<TD WIDTH=33>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">-</P>
			</TD>
			<TD WIDTH=261>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Show or hide the
				Tool Bar.</P>
			</TD>
			<TD WIDTH=50>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Show Status Bar</P>
			</TD>
			<TD WIDTH=33>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">-</P>
			</TD>
			<TD WIDTH=261>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Show or hide the
				Status Bar.</P>
			</TD>
			<TD WIDTH=50>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Google Earth
				View...</P>
			</TD>
			<TD WIDTH=33>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><IMG SRC="manual_html_1aa13a48.png" ALIGN=BOTTOM WIDTH=13 HEIGHT=13 BORDER=0></P>
			</TD>
			<TD WIDTH=261>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Show Google Earth
				View.</P>
			</TD>
			<TD WIDTH=50>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Google Map View...</P>
			</TD>
			<TD WIDTH=33>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><IMG SRC="manual_html_3ae47029.png" ALIGN=BOTTOM WIDTH=13 HEIGHT=13 BORDER=0></P>
			</TD>
			<TD WIDTH=261>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Show Google Map
				View.</P>
			</TD>
			<TD WIDTH=50>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Input Monitor 1...</P>
			</TD>
			<TD WIDTH=33>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">-</P>
			</TD>
			<TD WIDTH=261>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Show the &quot;Input
				Monitor&quot; window for real-time input stream No.1.</P>
			</TD>
			<TD WIDTH=50>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Input Monitor 2...</P>
			</TD>
			<TD WIDTH=33>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">-</P>
			</TD>
			<TD WIDTH=261>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Show the &quot;Input
				Monitor&quot; window for real-time input stream No.2.</P>
			</TD>
			<TD WIDTH=50>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Center Origin</P>
			</TD>
			<TD WIDTH=33>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><IMG SRC="manual_html_m43222377.png" ALIGN=BOTTOM WIDTH=13 HEIGHT=13 BORDER=0></P>
			</TD>
			<TD WIDTH=261>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Move the
				coordinates origin to the center of the plot.</P>
			</TD>
			<TD WIDTH=50>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Fit Horizontal</P>
			</TD>
			<TD WIDTH=33>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><IMG SRC="manual_html_79677de5.png" ALIGN=BOTTOM WIDTH=13 HEIGHT=13 BORDER=0></P>
			</TD>
			<TD WIDTH=261>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Fit the horizontal
				range of the solution or observation data in the plot.</P>
			</TD>
			<TD WIDTH=50>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Fit Vertical</P>
			</TD>
			<TD WIDTH=33>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><IMG SRC="manual_html_m2e48cda4.png" ALIGN=BOTTOM WIDTH=13 HEIGHT=13 BORDER=0></P>
			</TD>
			<TD WIDTH=261>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Fit the vertical
				range of the solution data in the plot.</P>
			</TD>
			<TD WIDTH=50>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Show Track Point</P>
			</TD>
			<TD WIDTH=33>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><IMG SRC="manual_html_m6606cdd0.png" ALIGN=BOTTOM WIDTH=13 HEIGHT=13 BORDER=0></P>
			</TD>
			<TD WIDTH=261>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Show or hide the
				track point of the solution or observation data in the plot.</P>
			</TD>
			<TD WIDTH=50>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Fix Track Center</P>
			</TD>
			<TD WIDTH=33>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><IMG SRC="manual_html_m3e71dfbe.png" ALIGN=BOTTOM WIDTH=13 HEIGHT=13 BORDER=0></P>
			</TD>
			<TD WIDTH=261>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Fix the track
				point on the center of the plot.</P>
			</TD>
			<TD WIDTH=50>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Fix Track
				Horizontal</P>
			</TD>
			<TD WIDTH=33>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><IMG SRC="manual_html_6e5b157d.png" ALIGN=BOTTOM WIDTH=13 HEIGHT=13 BORDER=0></P>
			</TD>
			<TD WIDTH=261>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Fix the track
				point horizontally on the plot.</P>
			</TD>
			<TD WIDTH=50>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Fix Track Vertical</P>
			</TD>
			<TD WIDTH=33>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><IMG SRC="manual_html_bfba6a0.png" ALIGN=BOTTOM WIDTH=13 HEIGHT=13 BORDER=0></P>
			</TD>
			<TD WIDTH=261>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Fix the track
				point vertically on the plot</P>
			</TD>
			<TD WIDTH=50>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Show Map Image</P>
			</TD>
			<TD WIDTH=33>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><IMG SRC="manual_html_362b0490.png" ALIGN=BOTTOM WIDTH=13 HEIGHT=13 BORDER=0></P>
			</TD>
			<TD WIDTH=261>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Show or hide the
				map image.</P>
			</TD>
			<TD WIDTH=50>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Show
				Path/Waypoints</P>
			</TD>
			<TD WIDTH=33>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><IMG SRC="manual_html_552a9e8b.png" ALIGN=BOTTOM WIDTH=13 HEIGHT=13 BORDER=0></P>
			</TD>
			<TD WIDTH=261>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Show or hide the
				map path data.</P>
			</TD>
			<TD WIDTH=50>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Animation Start</P>
			</TD>
			<TD WIDTH=33>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><IMG SRC="manual_html_5ef19f4f.png" ALIGN=BOTTOM WIDTH=13 HEIGHT=13 BORDER=0></P>
			</TD>
			<TD WIDTH=261>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Start the
				animation of the plot.</P>
			</TD>
			<TD WIDTH=50>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Animation Stop</P>
			</TD>
			<TD WIDTH=33>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><IMG SRC="manual_html_56d16772.png" ALIGN=BOTTOM WIDTH=13 HEIGHT=13 BORDER=0></P>
			</TD>
			<TD WIDTH=261>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Stop the animation
				of the plot.</P>
			</TD>
			<TD WIDTH=50>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=33 HEIGHT=16>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Help</P>
			</TD>
			<TD WIDTH=117>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">About...</P>
			</TD>
			<TD WIDTH=33>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">-</P>
			</TD>
			<TD WIDTH=261>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Show the
				&quot;About...&quot; dialog.</P>
			</TD>
			<TD WIDTH=50>
				<P ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
		</TR>
	</TBODY>
</TABLE>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<H2 CLASS="western" STYLE="page-break-before: always"><A NAME="__RefHeading__24391_755379278"></A><A NAME="_Toc352540059"></A>
3.8	View and Plot Observation Data with RTKPLOT</H2>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in">RTKPLOT is also used to view and plot
the RINEX observation data as well as satellite visbility analysis.</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<OL>
	<LI><P STYLE="margin-bottom: 0in">To plot the RINEX observation
	data, execute menu &quot;File&quot; -- &quot;Open Obs Data&quot; of
	RTKPLOT and select the RINEX observation and navigation message
	files. You can select multiple RINEX files. If you do not select the
	RINEX navigation message file, RTKPOST reads the observation data
	file paths with the extension replaced by <FONT FACE="Courier New, serif"><B>.*nav
	</B></FONT>(<FONT FACE="Courier New, serif"><B>.obs</B></FONT>) or
	<FONT FACE="Courier New, serif"><B>.yyN,.yyG,.yyH,.yyQ,.yyL,.yyP
	</B></FONT>(<FONT FACE="Courier New, serif"><B>.yyO</B></FONT>) as
	the GPS, GLONASS, SBAS, QZSS, Galileo or combined navigation data.
	If you want read the RINEX navigation message file separately,
	execute the menu &quot;File&quot; - &quot;Open Nav Messages&quot;.
	If the input files can be read properly, you can see a satellite
	visibility plot. You can use left-button or right-button drag to
	change the time span. You can also use some tool bar buttons as well
	as  for the solution plot.</P>
</OL>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><IMG SRC="manual_html_m27f59fdc.png" ALIGN=BOTTOM WIDTH=386 HEIGHT=326 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in">Figure 3.8-1   Satellite
Visibility Plot of RTKPLOT</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><BR>
</P>
<OL START=19>
	<LI><P STYLE="margin-bottom: 0in">By selecting the pull down menu in
	Tool Bar, you can switch the plot to the satellite visibility in
	skyplot (SkyPlot) or the plot of the number of visible satellites,
	the DOP/NSat plot (DOP/NSat), the SNR/Multipath/Elevation plot
	(SNR/MP/EL) and the SNR/Multipath - EL plot (SNR/MP-EL). To show the
	SNR plots, the observation data must contain SNR (C/N0) information.
	To show the proper multipath plots, the observation data must
	contain dual-frequency (L1-L2 for GPS, GLONASS and QZSS,  L1-L5 for
	Galileo, L2-L7 for BeiDou) pseudorange and carrier-phase. RTKPLOT
	internally generates MP LC (linear combination) with these
	observables to plot the multipath. To compute the elevation angle of
	satellites, RTKPLOT also need satellite positions. In case of RINEX
	NAV files input, the satellite positions are computed by using
	satellite ephemerides in RINEX NAV files. If the RINEX NAV files are
	not available, RTKPLOT alternatively uses NORAD TLE (two line
	element) data set for satellite positions. In this case, you must
	specify the receiver position as the latitude, longitude and height
	form in the &quot;Options&quot; dialog. You can select signals and
	satellites with upper pull-down menus on the tool bar. In the
	satellite selection, &quot;G&quot;, &quot;R&quot;, &quot;E&quot;,
	&quot;J&quot;, &quot;C&quot; and &quot;S&quot; mean GPS, GLONASS,
	Galileo, QZSS, BeiDou and SBAS, respectively.</P>
</OL>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><IMG SRC="manual_html_m53b9f184.png" ALIGN=BOTTOM WIDTH=386 HEIGHT=326 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in">Figure 3.8-2   Skyplot by
RTKPLOT</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><BR>
</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><IMG SRC="manual_html_1a7e8126.png" ALIGN=BOTTOM WIDTH=386 HEIGHT=326 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in">Figure 3.8-3   # of
Visible Satellites and DOP Plot by RTKPLOT</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><BR>
</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><IMG SRC="manual_html_444c0805.png" ALIGN=BOTTOM WIDTH=386 HEIGHT=326 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in">Figure 3.8-4  
SNR/Multipath Plot by RTKPLOT</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><BR>
</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><IMG SRC="manual_html_m1f85c771.png" ALIGN=BOTTOM WIDTH=386 HEIGHT=326 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in">Figure 3.8-5  
SNR/Multipath - Elevation Plot by RTKPLOT</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><BR>
</P>
<OL START=19>
	<LI><P STYLE="margin-bottom: 0in">You can apply the elevation mask
	by reading the elevation mask data by the menu &quot;File&quot; -
	&quot;Open Elev Mask&quot; and by set the option &quot; Elev Mask
	Pattern&quot; ON. For the format of the elevation mask data, refer
	the example file found in <FONT FACE="Courier New, serif"><B>&lt;install
	dir&gt;\rtklib_&lt;ver&gt;\data\elmask_sample.txt</B></FONT>.</P>
</OL>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><IMG SRC="manual_html_m6e9b7e0c.png" ALIGN=BOTTOM WIDTH=386 HEIGHT=326 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in">Figure 3.8-6   Elevation
Mask in Skyplot by RTKPLOT</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><BR>
</P>
<OL START=19>
	<LI><P STYLE="margin-bottom: 0in">By Executing the menu &quot;Edit&quot;
	- &quot;Obs Data Source&quot; or &quot;Obs Data QC&quot;, you can
	view the source of solutions or the QC result as the text form.</P>
</OL>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><IMG SRC="manual_html_36e83c37.png" ALIGN=BOTTOM WIDTH=448 HEIGHT=317 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in">Figure 3.8-7   QC Result
View by RTKPLOT</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><BR>
</P>
<OL START=19>
	<LI><P STYLE="margin-bottom: 0in">In ver. 2.4.2, the satellite
	visibility analysis function is added. With NORAD (North American
	Aerospace Defense Command) TLE (two line element) data set, you can
	predict GNSS satellite visibility by RTKPLOT anywhere and anytime.
	To enable this  feature, set the TLE data and the satellite number
	file path by &quot;Options&quot; dialog. The following figures show
	examples of these files.</P>
</OL>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><IMG SRC="manual_html_m38ce5159.png" ALIGN=BOTTOM WIDTH=448 HEIGHT=317 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><BR>
</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><IMG SRC="manual_html_28528aa9.png" ALIGN=BOTTOM WIDTH=448 HEIGHT=317 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-left: 0.25in; margin-bottom: 0in">Figure
3.8-8   Examples of TLE Data (upper) and Satellite Number File
(lower) 
</P>
<P ALIGN=CENTER STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">NORAD TLE data
files are freely available at CelesTrak (http://celestrack.com) or
SpaceTrack (http://www.space-track.org). You have to download TLE
data containing orbit elements of target GNSS satellites. For all of
GNSS satellites, you had better to use &quot;full catalog&quot; for
all available satellites provided by SpaceTrack. For more accurate
satellite positions, you had better to use newer TLE data.  Another
satellite number file is used to translate the TLE satellite numbers
to the GNSS satellite numbers like G23, R03, 139. A sample satellite
number file can be found at <FONT FACE="Courier New, serif"><B>&lt;install
dir&gt;\rtklib_&lt;ver&gt;\data\TLE_GNSS_SATNO.txt</B></FONT>. Note
that the correspondence of GNSS satellite numbers with satellites is
sometimes changed by the system constellation change. In this case,
you shall edit and modify the satellite number file by yourself.<BR>To
predict the GNSS satellite visibility, set user location as latitude,
longitude and height by &quot;Options&quot; dialog. You have to set
&quot;Receiver Position&quot; to &quot;Lat/Lon/Hgt&quot;. Then
execute the menu &quot;File&quot; - &quot;Visibility Analysis...&quot;,
you can see &quot;Time Span/Interval&quot; dialog.</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><IMG SRC="manual_html_6eb58ae9.png" ALIGN=BOTTOM WIDTH=244 HEIGHT=122 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in">Figure 3.8-9   Time
Span/Interval Dialog of RTKPLOT 
</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">By the dialog, set
&quot;Time Start&quot;, &quot;Time End&quot; in GPS Time, &quot;Interval&quot;
for the analysis and push &quot;OK&quot; button. You can obtain a
satellite visibility chart at the specified location. In the chart,
the colors indicate satellite system as <FONT COLOR="#008000">GPS</FONT>,
<FONT COLOR="#ff9900">GLONASS</FONT>, <FONT COLOR="#ff00ff">Galileo</FONT>,
<FONT COLOR="#0000cc">QZSS</FONT>, <FONT COLOR="#ff0000">BeiDou</FONT>
and <FONT COLOR="#3366cc">SBAS </FONT>as default<FONT COLOR="#3366cc">.</FONT>
You can switch the plot to Skyplot, DOP/NSat or SNR/MP/EL as same as
the observation data plots.</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><IMG SRC="manual_html_m252de245.png" ALIGN=BOTTOM WIDTH=387 HEIGHT=326 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in">Figure 3.8-10   Satellite
Visibility (Predicted) Plot by RTKPLOT 
</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><BR>
</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><IMG SRC="manual_html_m6c7a47d8.png" ALIGN=BOTTOM WIDTH=387 HEIGHT=326 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in">Figure 3.8-11   Skyplot
(Predicted) by RTKPLOT 
</P>
<P ALIGN=CENTER STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<OL START=19>
	<LI><P STYLE="margin-bottom: 0in">For the plotting options for
	solution data by RTKPLOT and the menus provided by RTKPLOT, refer
	3.7 View and Plot Solution data with RTKPLOT.</P>
</OL>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<H2 CLASS="western" STYLE="page-break-before: always"><A NAME="__RefHeading__24393_755379278"></A><A NAME="_Toc240041971"></A><A NAME="_Toc239994137"></A><A NAME="_Toc239934877"></A><A NAME="_Toc239934764"></A><A NAME="_Toc352540060"></A>
3.9	Download GNSS Products and Data with RTKGET</H2>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in">For PPP (precise point positioning)
analysis, you would often need to download IGS (International GNSS
service) precise GNSS products like satellite orbit and clock
information. In other cases, you might want to download the
observation data of a CORS (continuous operating reference stations)
network from a GNSS data archive via Internet. To download these GNSS
related products and data, RTKLIB offers a useful GUI download
utility AP RTKGET. RTKGET is newly added in ver. 2.4.2.</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<OL>
	<LI><P STYLE="margin-bottom: 0in">	Execute the binary AP file
	<FONT FACE="Courier New, serif"><B>&lt;install
	dir&gt;\rtklib_&lt;ver&gt;\bin\rtkget.exe</B></FONT>. You can see
	the main window of RTKGET.</P>
</OL>
<P STYLE="margin-left: 0.29in; margin-bottom: 0in"><BR>
</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><IMG SRC="manual_html_4b340b6e.png" ALIGN=BOTTOM WIDTH=368 HEIGHT=286 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in">Figure 3.9-1   Main Window
of RTKGET 
</P>
<P ALIGN=CENTER STYLE="margin-left: 0.59in; margin-bottom: 0in"><BR>
</P>
<OL START=2>
	<LI><P STYLE="margin-bottom: 0in">	At first, you have to configure
	the URL list file for GNSS data. Push    Options...  button in the
	main window. You can see the &quot;Options&quot; dialog.</P>
</OL>
<P ALIGN=CENTER STYLE="margin-left: 0.59in; margin-bottom: 0in"><BR>
</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><IMG SRC="manual_html_m2b609656.png" ALIGN=BOTTOM WIDTH=298 HEIGHT=231 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in">Figure 3.9-2   Options
Dialog of RTKGET 
</P>
<P ALIGN=CENTER STYLE="margin-left: 0.59in; margin-bottom: 0in"><BR>
</P>
<OL START=3>
	<LI><P STYLE="margin-bottom: 0in">	Fill in the file path or select
	the file by pushing   ...  of &quot;URL List File for GNSS Data&quot;.
	Refer Appendix B.5 for the format of the file. An example of the URL
	list file for GNSS data is found at <FONT FACE="Courier New, serif"><B>&lt;install
	dir&gt;\rtklib_&lt;ver&gt;\data\URL_LIST.txt</B></FONT>. If you
	leave the field blank, RTKGET uses the default URL List file
	<FONT FACE="Courier New, serif"><B>&lt;install
	dir&gt;\rtklib_&lt;ver&gt;\data\URL_LIST.txt</B></FONT>.</P>
</OL>
<P STYLE="margin-left: 0.29in; margin-bottom: 0in"><BR>
</P>
<OL START=4>
	<LI><P STYLE="margin-bottom: 0in">	Select download data type by the
	left list-box in the main window. You can select multiple data types
	in the list. By using combo-box above the list-box, you can filter
	the list by data type categories. The URL address of download data
	is shown at the center of the first message area. The local
	directory is also shown in the second message area.</P>
</OL>
<P STYLE="margin-left: 0.29in; margin-bottom: 0in"><BR>
</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><IMG SRC="manual_html_67055808.png" ALIGN=BOTTOM WIDTH=368 HEIGHT=286 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in">Figure 3.9-3   Selection
of Download Data Type by RTKGET 
</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.29in; margin-bottom: 0in"><BR>
</P>
<OL START=5>
	<LI><P STYLE="margin-bottom: 0in">  Specify the time span in GPS
	Time with &quot;Start&quot;, &quot;End&quot; and &quot;Intv&quot;
	fields. The time keywords in the URL address of download data are
	replace by the time specified as the time span. If the URL address
	contains the keyword <FONT FACE="Courier New, serif"><B>%N</B></FONT>,
	the keyword is replaced by the number in the &quot;No.&quot; field.
	To  specify a sequence of numbers, use &quot;<FONT FACE="Courier New, serif"><B>-</B></FONT>&quot;
	to express the range like &quot;<FONT FACE="Courier New, serif"><B>1-99</B></FONT>&quot;
	in the &quot;No.&quot; field.</P>
</OL>
<P STYLE="margin-left: 0.29in; margin-bottom: 0in"><BR>
</P>
<OL START=6>
	<LI><P STYLE="margin-bottom: 0in"> The URL address contains keyword
	<FONT FACE="Courier New, serif"><B>%s</B></FONT>, <FONT FACE="Courier New, serif"><B>%S</B></FONT>
	or <FONT FACE="Courier New, serif"><B>%r</B></FONT>, the keyword is
	replaced by the station names selected in the right list-box
	&quot;Stations&quot;. To select the station name, push  ...  button
	at the right upper corner in the main window.  You can see the
	&quot;Stations&quot; dialog. You can input or edit the station name
	lists in the dialog. A line of the station name lists indicate a
	station name to be used to replace the keywords in the URL address.
	To load station name list from a external text file, push    Load...
	  button to select the file. You can save the station name list to
	external text file by pushing    Save...   button. The external text
	file is simple text file containing station names as text lines.
	After input or edit the station name list, push    OK    button to
	close the dialog and set the station name list to the main window.</P>
</OL>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><BR><IMG SRC="manual_html_m2a5a0f8a.png" ALIGN=BOTTOM WIDTH=184 HEIGHT=272 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in">Figure 3.9-4   Stations
Dialog of RTKGET 
</P>
<P ALIGN=CENTER STYLE="margin-left: 0.29in; margin-bottom: 0in"><BR>
</P>
<OL START=7>
	<LI><P STYLE="margin-bottom: 0in">	In case of FTP download, set &quot;FTP
	Login&quot; and &quot;Password&quot; for FTP server login. For the
	most of the anonymous FTP servers, you can use &quot;anonymous&quot;
	and your E-mail address for the fileds. Then check or uncheck the
	following download options:<BR>(a) Skip Existing Files: Set whether
	you skip the download or not if the local file exists<BR>(b)
	Unzip/Uncompact Files: Set whether you unzip of uncompress the
	download files if these are compressed.<BR>(c) Local Directory:
	Check and set the local directory path for downloaded files. Push   
	...   to select directory by the &quot;Directory Selection&quot;
	dialog . If not checked, the default download directory in the URL
	list file. The directory path can contain keywords to be replaced by
	date, time, station name and envrionment variable as same as URL
	list. Push    ?    button to show detailed replacement in the
	directory path.</P>
</OL>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><BR><IMG SRC="manual_html_m3f9dfc30.png" ALIGN=BOTTOM WIDTH=266 HEIGHT=137 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in">Figure 3.9-5   Keyword
Replacement Dialog of RTKGET 
</P>
<P ALIGN=CENTER STYLE="margin-left: 0.29in; margin-bottom: 0in"><BR>
</P>
<OL START=8>
	<LI><P STYLE="margin-bottom: 0in">	Select station names in
	&quot;Stations&quot; list-box. Push    A    button to select all of
	stations and   D    button to deselect all of stations.</P>
</OL>
<P STYLE="margin-left: 0.29in; margin-bottom: 0in"><BR>
</P>
<OL START=9>
	<LI><P STYLE="margin-bottom: 0in">	Push    Download    button to
	start download. The third message area shows the download status
	indicator for each file. The indicator &quot;<FONT FACE="Courier New, serif"><B>_</B></FONT>&quot;
	means in progress, &quot;<FONT FACE="Courier New, serif"><B>o</B></FONT>&quot;
	means download OK, &quot;<FONT FACE="Courier New, serif"><B>.</B></FONT>&quot;
	means skipped, &quot;<FONT FACE="Courier New, serif"><B>x</B></FONT>&quot;
	means no data and &quot;<FONT FACE="Courier New, serif"><B>X</B></FONT>&quot;
	means some download error. To abort the download halfway, push   
	Abort     button. Even in pushing the button, the last download
	still in progress cannot canceled. Please wait a while to finish the
	last download to abort</P>
</OL>
<P STYLE="margin-left: 0.29in; margin-bottom: 0in"><BR>
</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><IMG SRC="manual_html_3f0cf7a0.png" ALIGN=BOTTOM WIDTH=368 HEIGHT=286 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in">Figure 3.9-6   Data
Downloading by RTKGET 
</P>
<P STYLE="margin-left: 0.29in; margin-bottom: 0in"><BR>
</P>
<OL START=10>
	<LI><P STYLE="margin-bottom: 0in">	After completing all of the
	downloads or aborting the download, push    Files...   button in the
	main window to execute Windows explorer showing the downloaded local
	directory. To see the download log, push    Log...    button. You
	can see the download log in &quot;Text Viewer&quot; window. To
	enable the download log function, you have to set the &quot;Download
	Log File&quot; field in the &quot;Options&quot; dialog. If &quot;Append&quot;
	checked for the download log, the logs are added to the existing log
	file if it exists. If not checked, the download log is newly
	generated for every tries of downloads.</P>
</OL>
<P STYLE="margin-left: 0.29in; margin-bottom: 0in"><BR>
</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><IMG SRC="manual_html_md6e232c.png" ALIGN=BOTTOM WIDTH=448 HEIGHT=317 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in">Figure 3.9-7   Download
Log View by RTKGET 
</P>
<P ALIGN=CENTER STYLE="margin-left: 0.59in; margin-bottom: 0in"><BR>
</P>
<OL START=11>
	<LI><P STYLE="margin-bottom: 0in">	To test GNSS data existence as
	local files before actual data download, push    Test...   button
	after settings as same as the actual download described above. You
	can see the local data availability report in the &quot;Text Viewer&quot;
	window. You can save the report by pushing    Save...   button and
	specify the file path in the file save dialog. The number of columns
	and date format of the local data availability report can be
	modified by the &quot;Options&quot; dialog.</P>
</OL>
<P STYLE="margin-left: 0.29in; margin-bottom: 0in"><BR>
</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><IMG SRC="manual_html_78bae650.png" ALIGN=BOTTOM WIDTH=448 HEIGHT=317 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in">Figure 3.9-8   Local File
Test View by RTKGET 
</P>
<P ALIGN=CENTER STYLE="margin-left: 0.59in; margin-bottom: 0in"><BR>
</P>
<OL START=12>
	<LI><P STYLE="margin-bottom: 0in">	By default, the detailed log for
	the download progress and errors is automatically deleted. To keep
	such error logs, check &quot;Keep Error Info on Download Error&quot;
	in the &quot;Options&quot; dialog. The detailed error log is saved
	as the file <FONT FACE="Courier New, serif"><B>&lt;local
	dir&gt;\&lt;file&gt;.err</B></FONT> for each download file. To keep
	remote file list file in order to analyze troubles easily, check
	&quot;Keep Remote Directory Listing&quot; as well. The remote file
	list is saved as the file <FONT FACE="Courier New, serif"><B>.listing</B></FONT>
	in the current directory. 
	</P>
</OL>
<P ALIGN=CENTER STYLE="margin-left: 0.59in; margin-bottom: 0in"><BR>
</P>
<H2 CLASS="western" STYLE="page-break-before: always"><A NAME="__RefHeading__24395_755379278"></A><A NAME="_Toc352540061"></A>
3.10	NTRIP Browser</H2>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in">NTRIP (Networked Transport of RTCM via
Internet Protocol) is a communication protocol to interchange
GPS/GNSS related data such as receiver raw observation data,
ephemerides and corrections for DGPS or RTK-GPS.  NTRIP specifies the
table format of so-called Source Table, which represents contents
list of provided data by NTRIP servers. RTKLIB includes a simple
browser for NTRIP Source Tables.</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<OL>
	<LI><P STYLE="margin-bottom: 0in">Execute the binary AP file
	<FONT FACE="Courier New, serif"><B>rtklib_&lt;ver&gt;\bin\srctblbrows.exe</B></FONT>.
	You can see the main window of NTRIP Source Table Browser.</P>
</OL>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><IMG SRC="manual_html_6be0becd.png" ALIGN=BOTTOM WIDTH=520 HEIGHT=305 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in">Figure 3.10-1   Main
Window of NTRIP Browser 
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<OL START=2>
	<LI><P STYLE="margin-bottom: 0in">Push 
	<IMG SRC="manual_html_m8b38a08.png" ALIGN=BOTTOM WIDTH=15 HEIGHT=15 BORDER=0>
	button upper left in the main window, leaving right pull down menu
	of NTRIP caster list blank. If the bottom status bar shows
	&quot;connecting...&quot; and then &quot;update caster list&quot;,
	the NTRIP caster list is updated. If the pull down menu is blank,
	the browser acquires the NTRIP caster list from the default NTRIP
	info caster <FONT FACE="Courier New, serif"><B>rtcm-ntrip.org:2101</B></FONT>
	and update the list. To change the source of the list, fill the
	NTRIP caster address as the form of <FONT FACE="Courier New, serif"><B>&lt;address&gt;:&lt;port&gt;
	</B></FONT>in the pull down menu and push 
	<IMG SRC="manual_html_m8b38a08.png" ALIGN=BOTTOM WIDTH=15 HEIGHT=15 BORDER=0>
	button. If you omit port number, the browser uses the default port
	number 2101.</P>
</OL>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<OL START=3>
	<LI><P STYLE="margin-bottom: 0in">Select the caster in the pull down
	menu and push 
	<IMG SRC="manual_html_m7a923992.png" ALIGN=BOTTOM WIDTH=14 HEIGHT=14 BORDER=0>
	button. If the status bar shows &quot;source table received&quot;,
	the browser properly received a NTRIP Source Table from the selected
	NTRIP caster and shows it in the window. The status bar also
	indicate the error message if a problem arises.</P>
</OL>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><IMG SRC="manual_html_2b97edc6.png" ALIGN=BOTTOM WIDTH=440 HEIGHT=337 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in">Figure 3.10-2   NTRIP
Stream List View by NTRIP Browser 
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<OL START=4>
	<LI><P STYLE="margin-bottom: 0in">By pushing field title, you can
	sort the list by the field column. You also can push  STR ,  CAS , 
	NET ,  SRC  to switch the contents of the Source Table to Stream
	List, Caster List, Network List and Original Source Table.</P>
</OL>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><IMG SRC="manual_html_4f0b64a4.png" ALIGN=BOTTOM WIDTH=440 HEIGHT=337 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in">Figure 3.10-3   NTRIP
Source Table View by NTRIP Browser 
</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><BR>
</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><BR>
</P>
<OL START=5>
	<LI><P STYLE="margin-bottom: 0in">By pushing the  MAP  in Tool Bar,
	you can open the map view of the positions of the NTRIP mount points
	by Google Map. By click the marker in the map view, you can show the
	detail information of the mount point. By selecting a mount point in
	the NTRIP browser window, indicate the mount point position in the
	map by change the marker's color (red). 
	</P>
</OL>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><IMG SRC="manual_html_5bc62d01.png" ALIGN=BOTTOM WIDTH=420 HEIGHT=281 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in">Figure 3.10-4   Map View
of Station Positions by NTRIP Browser 
</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><BR>
</P>
<H2 CLASS="western" STYLE="page-break-before: always"><A NAME="__RefHeading__24397_755379278"></A><A NAME="_Toc352540062"></A><A NAME="_Toc240041972"></A><A NAME="_Toc239994138"></A><A NAME="_Toc239934878"></A><A NAME="_Toc239934765"></A>
3.11	Use CUI APs of RTKLIB</H2>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in">RTKLIB includes the following CUI APs.
These CUI APs only use standard ANSI C (C89) functions and a small
number of standard C libraries to ensure the portability. So you
could build these CUI APs on the non-Windows environment like LINUX,
UNIX, MAC OS X and so on. You can also build and execute these APs on
embedded CPU like ARM. Refer Appendix A CUI Command References for
these APs including command line options. For the procedure to build
these APs, refer 4.2 Build CUI APs of RTKLIB. Notes that you might
have to modify <FONT FACE="Courier New, serif"><B>makefile</B></FONT>
to adjust the build environment but the program itself does not need
to modify to port it on the most of environments.</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in">(1) 	RTKRCV</P>
<P STYLE="margin-bottom: 0in">	Real-time Positioning. The console AP
version of RTKNAVI.</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in">(2) 	RNX2RTKP</P>
<P STYLE="margin-bottom: 0in">	Post-Processing Analysis. The console
AP version of RTKPOST.</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in">(3)	POS2KML</P>
<P STYLE="margin-bottom: 0in">	Google Earth KML converter for
solution files.</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in">(4) 	CONVBIN</P>
<P STYLE="margin-bottom: 0in">	RINEX Converter of receiver raw data.
The console AP version of RTKCONV.</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in">(5) 	STR2STR</P>
<P STYLE="margin-bottom: 0in">	Stream Server. Console AP version of
STRSVR.</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<H1 CLASS="western"></H1>
<H1 CLASS="western" STYLE="page-break-before: always"><A NAME="__RefHeading__24399_755379278"></A><A NAME="_Toc240041973"></A><A NAME="_Toc239994139"></A><A NAME="_Toc239934879"></A><A NAME="_Toc239934766"></A><A NAME="_Toc352540063"></A><A NAME="_Toc350403706"></A>
4	Build APs or Develop User APs with RTKLIB</H1>
<H2 CLASS="western"><A NAME="__RefHeading__24401_755379278"></A><A NAME="_Toc352540064"></A><A NAME="_Toc350403707"></A>
<FONT COLOR="#333333">4.1	Rebuild GUI and CUI APs on Windows</FONT></H2>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT COLOR="#333333">To
modify some functions of RTKLIB or to install your new models to
RTKLIB, you may want to rebuild APs. To fix existing bugs, you also
may need to rebuild APs to apply patches. To rebuild GUI and CUI APs
on Windows, you need Embarcadero C++ Builder XE2 or XE3
(http://www.embarcadero.com). RTKLIB internally only utilizes
fundamental VCL (visual component library) functions provided by C++
builder. At least, the basic &quot;starter edition&quot; is enough to
rebuild RTKLIB APs. The following instructions shows how to rebuild
GUI and CUI APs on Windows.</FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<OL>
	<LI><P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT COLOR="#333333">Execute
	Embarcadero C++ Builder XE2 or XE3.</FONT></P>
</OL>
<P CLASS="western" ALIGN=LEFT STYLE="margin-left: 0.25in; margin-bottom: 0in">
<BR>
</P>
<OL START=2>
	<LI><P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT COLOR="#333333">Execute
	the menu &quot;File&quot; - &quot;Open Project...&quot; of C++
	builder to open the C++ builder project file of the target AP
	(</FONT><FONT COLOR="#333333"><FONT FACE="Courier New, serif"><B>&lt;app&gt;.cbproj
	or _&lt;app&gt;.cbproj, &lt;app&gt; </B></FONT></FONT><FONT COLOR="#333333">is
	the target AP like </FONT><FONT COLOR="#333333"><FONT FACE="Courier New, serif"><B>rtkpost</B></FONT></FONT><FONT COLOR="#333333">,
	</FONT><FONT COLOR="#333333"><FONT FACE="Courier New, serif"><B>rtkplot</B></FONT></FONT><FONT COLOR="#333333">
	or </FONT><FONT COLOR="#333333"><FONT FACE="Courier New, serif"><B>rtknavi</B></FONT></FONT><FONT COLOR="#333333">)
	in the application program directory (</FONT><FONT COLOR="#333333"><FONT FACE="Courier New, serif"><B>&lt;install
	dir&gt;\rtklib_&lt;ver&gt;\app\&lt;app&gt; or &lt;install
	dir&gt;\rtklib_&lt;ver&gt;\app\&lt;app&gt;\bcc\</B></FONT></FONT><FONT COLOR="#333333">).</FONT></P>
</OL>
<P CLASS="western" ALIGN=LEFT STYLE="margin-left: 0.25in; margin-bottom: 0in">
<BR>
</P>
<OL START=3>
	<LI><P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT COLOR="#333333">Execute
	the menu &quot;Project&quot; - &quot;Rebuild &lt;app&gt;&quot; of
	C++ builder to rebuild the target AP.</FONT></P>
</OL>
<P CLASS="western" ALIGN=LEFT STYLE="margin-left: 0.25in; margin-bottom: 0in">
<BR>
</P>
<OL START=4>
	<LI><P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT COLOR="#333333">Execute
	(double click the file or input the command) the Windows batch file
	</FONT><FONT COLOR="#333333"><FONT FACE="Courier New, serif"><B>install.bat</B></FONT></FONT><FONT COLOR="#333333">
	in the same directory as the project file. It copies a newly built
	executable binary program to the directory of RTKLIB binary programs
	(</FONT><FONT COLOR="#333333"><FONT FACE="Courier New, serif"><B>&lt;install
	dir&gt;\rtklib_&lt;ver&gt;\bin</B></FONT></FONT><FONT COLOR="#333333">).</FONT></P>
</OL>
<P CLASS="western" ALIGN=LEFT STYLE="margin-left: 0.25in; margin-bottom: 0in">
<BR>
</P>
<OL START=5>
	<LI><P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT COLOR="#333333">To
	rebuild all of the GUI APs or the CUI APs, open the C++ builder
	group project file </FONT><FONT COLOR="#333333"><FONT FACE="Courier New, serif"><B>&lt;install
	dir&gt;\rtklib_&lt;ver&gt;\app\rtklib_winapp.gourpproj</B></FONT></FONT><FONT COLOR="#333333">
	or </FONT><FONT COLOR="#333333"><FONT FACE="Courier New, serif"><B>&lt;install
	dir&gt;\rtklib_&lt;ver&gt;\app\rtklib_consapp.gourpproj. </B></FONT></FONT><FONT COLOR="#333333">Execute
	the menu &quot;Project&quot; - &quot;Build All Projects&quot; of C++
	builder. Execute the batch file </FONT><FONT COLOR="#333333"><FONT FACE="Courier New, serif"><B>install_winapp.bat</B></FONT></FONT><FONT COLOR="#333333">
	or </FONT><FONT COLOR="#333333"><FONT FACE="Courier New, serif"><B>install_consapp.bat</B></FONT></FONT><FONT COLOR="#333333">
	in the same directory to copy them to the binary program directory.</FONT></P>
</OL>
<P CLASS="western" STYLE="margin-left: 0.29in; margin-bottom: 0in"><BR>
</P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2"><A NAME="_Toc350403708"></A>
<BR>
</P>
<H2 CLASS="western" STYLE="page-break-before: always"><A NAME="__RefHeading__24403_755379278"></A><A NAME="_Toc352540065"></A>
<FONT COLOR="#333333">4.2	Build CUI APs</FONT></H2>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT COLOR="#333333">To
build CUI APs, you can use many C compilers like gcc. The RTKLIB
package includes standard </FONT><FONT COLOR="#333333"><FONT FACE="Courier New, serif"><B>makefile</B></FONT></FONT><FONT COLOR="#333333">
for gcc. According to your compiler, libraries or directories, you
may need to modify the </FONT><FONT COLOR="#333333"><FONT FACE="Courier New, serif"><B>makefile
</B></FONT></FONT><FONT COLOR="#333333">to generate APs depending to
your environment.</FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<OL>
	<LI><P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT COLOR="#333333">Move
	to the application program directory (</FONT><FONT COLOR="#333333"><FONT FACE="Courier New, serif"><B>rtklib_&lt;ver&gt;/app/&lt;app&gt;</B></FONT></FONT><FONT COLOR="#333333">)
	of the target AP.<BR></FONT><FONT COLOR="#333333"><FONT FACE="Courier New, serif"><B>&gt;&gt;
	cd &lt;install_dir&gt;/rtklib_&lt;ver&gt;/app/&lt;app&gt;</B></FONT></FONT></P>
</OL>
<P CLASS="western" ALIGN=LEFT STYLE="margin-left: 0.25in; margin-bottom: 0in">
<BR>
</P>
<OL START=2>
	<LI><P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT COLOR="#333333">Move
	to </FONT><FONT COLOR="#333333"><FONT FACE="Courier New, serif"><B>gcc</B></FONT></FONT><FONT COLOR="#333333">
	directory.<BR></FONT><FONT COLOR="#333333"><FONT FACE="Courier New, serif"><B>&gt;&gt;
	cd gcc</B></FONT></FONT></P>
</OL>
<P CLASS="western" ALIGN=LEFT STYLE="margin-left: 0.25in; margin-bottom: 0in">
<BR>
</P>
<OL START=3>
	<LI><P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT COLOR="#333333">Edit
	and modify </FONT><FONT COLOR="#333333"><FONT FACE="Courier New, serif"><B>makefile</B></FONT></FONT><FONT COLOR="#333333">
	to adjust the file to your environment.<BR></FONT><FONT COLOR="#333333"><FONT FACE="Courier New, serif"><B>&gt;&gt;
	vi makefile</B></FONT></FONT></P>
</OL>
<P CLASS="western" ALIGN=LEFT STYLE="margin-left: 0.25in; margin-bottom: 0in">
<BR>
</P>
<OL START=4>
	<LI><P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT COLOR="#333333">Execute
	</FONT><FONT COLOR="#333333"><FONT FACE="Courier New, serif"><B>make</B></FONT></FONT><FONT COLOR="#333333">
	to build the AP </FONT><FONT COLOR="#333333">and </FONT><FONT COLOR="#333333"><FONT FACE="Courier New, serif"><B>make
	install</B></FONT></FONT><FONT COLOR="#333333"> to install the
	binary file to appropriate BIN directory.<BR></FONT><FONT COLOR="#333333"><FONT FACE="Courier New, serif"><B>&gt;&gt;
	make<BR>&gt;&gt; make install</B></FONT></FONT></P>
</OL>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2"><A NAME="_Toc350403709"></A>
<BR>
</P>
<H2 CLASS="western" STYLE="page-break-before: always"><A NAME="__RefHeading__24405_755379278"></A><A NAME="_Toc352540066"></A>
<FONT COLOR="#333333">4.3	</FONT>Develop and Link User APs with
RTKLIB</H2>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT COLOR="#333333">RTKLIB
provide the following general purpose C-functions callable from user
AP (application program). User can use these function to develop user
original positioning APs.</FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
<BR>
</P>
<OL>
	<LI><P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
	<FONT COLOR="#333333">Matrix and vector functions</FONT></P>
	<LI><P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
	<FONT COLOR="#333333">Time and string functions</FONT></P>
	<LI><P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
	<FONT COLOR="#333333">Coordinates transformation and geoid model</FONT></P>
	<LI><P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
	<FONT COLOR="#333333">Navigation processing</FONT></P>
	<LI><P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
	<FONT COLOR="#333333">Positioning models (troposphere, ionosphere,
	antenna PCV)</FONT></P>
	<LI><P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
	<FONT COLOR="#333333">SBAS DGPS/DGNSS correction</FONT></P>
	<LI><P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
	<FONT COLOR="#333333">Single point positioning</FONT></P>
	<LI><P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
	<FONT COLOR="#333333">Carrier-based and code-based relative
	positioning</FONT></P>
	<LI><P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
	<FONT COLOR="#333333">OTF integer ambiguity resolution</FONT></P>
	<LI><P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
	<FONT COLOR="#333333"> Receiver raw binary data input</FONT></P>
	<LI><P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
	<FONT COLOR="#333333"> Positioning solution/NMEA input/output</FONT></P>
	<LI><P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
	<FONT COLOR="#333333"> RINEX observation data/navigation message
	input/output</FONT></P>
	<LI><P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
	<FONT COLOR="#333333"> Precise ephemeris input</FONT></P>
	<LI><P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
	<FONT COLOR="#333333"> Stream data communication library</FONT></P>
	<LI><P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
	<FONT COLOR="#333333"> NTRIP (Networked Transport of RTCM via
	Internet Protocol) library</FONT></P>
	<LI><P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
	<FONT COLOR="#333333"> RTK-GPS/GNSS positioning server</FONT></P>
	<LI><P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
	<FONT COLOR="#333333"> RTCM 2.3 and 3.0/3.1/3.2 message handling</FONT></P>
	<LI><P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
	<FONT COLOR="#333333">Downloader functions</FONT></P>
</OL>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in">	The following instructions shows the
way to utilize the library of RTKLIB in user AP.</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<OL>
	<LI><P STYLE="margin-bottom: 0in">Add the following include
	directive to the source program of user AP.<BR><FONT FACE="Courier New, serif"><B>#include
	&quot;rtklib.h&quot;</B></FONT><BR><BR>
	</P>
	<LI><P STYLE="margin-bottom: 0in">Set the following compiler option
	to add RTKLIB source directory path to compiler include paths.<BR><FONT FACE="Courier New, serif"><B>-I
	rtklib_&lt;ver&gt;\src<BR></B></FONT><BR>
	</P>
	<LI><P STYLE="margin-bottom: 0in">Add the necessary RTKLIB library
	source files to source programs set for the AP build. Refer Appendix
	C Library APIs for the library function list and source programs
	provided by RTKLIB.</P>
</OL>
<H1 CLASS="western" STYLE="page-break-before: always"><A NAME="__RefHeading__24407_755379278"></A><A NAME="_Toc352540067"></A><A NAME="_Toc240041974"></A><A NAME="_Toc239994140"></A><A NAME="_Toc239934880"></A><A NAME="_Toc239934767"></A><A NAME="_Toc156816697"></A>
Appendix A	CUI Command References</H1>
<H2 CLASS="western"><A NAME="__RefHeading__24409_755379278"></A><A NAME="_Toc240041975"></A><A NAME="_Toc239994141"></A><A NAME="_Toc239934881"></A><A NAME="_Toc239934768"></A><A NAME="_Toc352540068"></A>
<SPAN LANG="da-DK">A.1	RTKRCV</SPAN></H2>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=2><B>SYNOPSIS</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>rtkrcv
[-s][-p port|-d dev][-o file][-t level]</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=2><B>DESCRIPTION</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">A command line version
of the real-time positioning AP by RTKLIB. To start or stop RTK
server, to configure options or to print solution/status, login a
console and input commands. As default, stdin/stdout are used for the
console. Use -p option for network login with telnet protocol. To
show the available commands, type ? or help on the console. The
initial processing options are loaded from default configuration file
<FONT FACE="Courier New, serif"><B>rtkrcv.conf</B></FONT>. To change
the file, use -o option. To configure the processing options, edit
the configuration file or use set, load or save command on the
console. To shutdown the program, use shutdown command on the console
or send the USR2 signal to the process. For configuration file, refer
B.4.</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=2><B>OPTIONS</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>-s
        start RTK server on program startup</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>-p
port    port number for telnet console</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>-m
port    port number for monitor stream</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>-d
dev     terminal device for console</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>-o
file    configuration file</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>-r
level   output solution status file (0:off,1:states,2:residuals)</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>-t
level   debug trace level (0:off,1-5:on)</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=2><B>COMMANDS</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>start</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>Start
RTK server. No need the command if the program runs with -s option.</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>stop</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>Stop
RTK server.</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>restart</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>Restart
RTK server. If the processing options are set, execute the command to
enable the changes.</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>solution
[cycle]</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>Show
solutions. Without option, only one solution is shown. With option,
the solution is displayed at intervals of cycle (s). To stop cyclic
display, send break (ctr-C).</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>status
[cycle]</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>Show
RTK status. Use option cycle for cyclic display.</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>satellite
[cycle]</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>Show
satellite status. Use option cycle for cyclic display.</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>observ
[cycle]</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>Show
observation data. Use option cycle for cyclic display.</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>navidata
[cycle]</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>Show
navigation data. Use option cycle for cyclic display.</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>stream
[cycle]</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>Show
stream status. Use option cycle for cyclic display.</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>error</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>Show
error/warning messages. To stop messages, send break (ctr-C).</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>option
[opt]</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>Show
the values of processing options. Without option, all options are
displayed. With option, only pattern-matched options are displayed.</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>set
opt [val]</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>Set
the value of a processing option to val. Without option val, prompt
message is shown to input the value. The change of the processing
option is not enabled before RTK server is restarted.</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>load
[file]</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>Load
processing options from file. Without option, default file
rtkrcv.conf is used. To enable the changes, restart RTK server.</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>save
[file]</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>Save
current processing options to file. Without option, default file
rtkrcv.conf is used.</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>log
[file|off]</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>Record
console log to file. To stop recording the log, use option off.</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>help|?
[path]</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>Show
the command list. With option path, the stream path options are
shown.</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>exit</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>Exit
and logout console. The status of RTK server is not affected by the
command.</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>shutdown</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>Shutdown
RTK server and exit the program.</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>!command
[arg...]</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>Execute
command by the operating system shell. Do not use the interactive
command.</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=2><B>NOTES</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>Short
form of a command is allowed. In case of the short form, the command
is distinguished according to header characters.</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<H2 CLASS="western" STYLE="page-break-before: always"><A NAME="__RefHeading__24411_755379278"></A><A NAME="_Toc352540069"></A>
<SPAN LANG="da-DK">A.2	RNX2RTKP</SPAN></H2>
<P LANG="da-DK" CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=2><SPAN LANG="da-DK"><B>SYNOPSIS</B></SPAN></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>rnx2rtkp
[option ...] file file [...]</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=2><B>DESCRIPTION</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">Read RINEX
OBS/NAV/GNAV/HNAV/CLK, SP3, SBAS message log files and compute
receiver (rover) positions and output position solutions.</P>
<P CLASS="western" STYLE="margin-bottom: 0in">The first RINEX OBS
file shall contain receiver (rover) observations. For the relative
mode, the second RINEX OBS file shall contain reference (base
station) receiver observations. At least one RINEX NAV/GNAV/HNAV file
shall be included in input files. To use SP3 precise ephemeris,
specify the path in the files. The extension of the SP3 file shall be<FONT FACE="Courier New, serif"><B>
.sp3</B></FONT> or <FONT FACE="Courier New, serif"><B>.eph</B></FONT>.
All of the input file paths can include wild-cards (<FONT FACE="Courier New, serif"><B>*</B></FONT>).
To avoid command line deployment of wild-cards, use &quot;...&quot;
for paths with wild-cards.</P>
<P CLASS="western" STYLE="margin-bottom: 0in">Command line options
are as follows ([]:default). With -k option, the processing options
are input from the configuration file. In this case, command line
options precede options in the configuration file. For the
configuration file, refer B.4.</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=2><B>OPTIONS</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>-?
       print help</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>-k
file   input options from configuration file [off]</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>-o
file   set output file [stdout]</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>-ts
ds ts start day/time (ds=y/m/d ts=h:m:s) [obs start time]</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>-te
de te end day/time   (de=y/m/d te=h:m:s) [obs end time]</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>-ti
tint  time interval (sec) [all]</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>-p
mode   mode (0:single,1:dgps,2:kinematic,3:static,4:moving-base,</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">               
<FONT FACE="Courier New, serif"><B>5:fixed,6:ppp-kinematic,7:ppp-static)
[2]</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>-m
mask   elevation mask angle (deg) [15]</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>-f
freq   number of frequencies for relative mode
(1:L1,2:L1+L2,3:L1+L2+L5) [2]</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>-v
thres  validation threshold for integer ambiguity (0.0:no AR) [3.0]</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>-b
       backward solutions [off]</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>-c
       forward/backward combined solutions [off]</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>-i
       instantaneous integer ambiguity resolution [off]</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>-h
       fix and hold for integer ambiguity resolution [off]</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>-e
       output x/y/z-ecef position [latitude/longitude/height]</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>-a
       output e/n/u-baseline [latitude/longitude/height]</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>-n
       output NMEA-0183 GGA sentence [off]</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>-g
       output latitude/longitude in the form of ddd mm ss.ss
[ddd.ddd]</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>-t
       output time in the form of yyyy/mm/dd hh:mm:ss.ss [sssss.ss]</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>-u
       output time in utc [gpst]</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>-d
col    number of decimals in time [3]</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>-s
sep    field separator [' ']</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>-r
x y z  reference (base) receiver ecef pos (m) [average of single pos]</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>-l
lat lon hgt reference (base) receiver latitude/longitude/height
(deg/m)</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>-y
level  output solution status (0:off,1:states,2:residuals) [0]</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>-x
level  debug trace level (0:off) [0]</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=2><B>EXAMPLES</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">Example 1. Kinematic
Positioning, L1+L2, output Latitude/Longitude/Height to STDOUT.</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>&gt;
rnx2rtkp 07590920.05o 30400920.05o 30400920.05n</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in">Example 2. Single Point
Positioning, El Mask=15deg, output NMEA GGA to file out.pos</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>&gt;
rnx2rtkp -p 0 -m 15 -n -o out.pos 07590920.05o 30400920.05n</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in">Example 3. Static
Positioning, L1, time form yyyy/mm/dd hh:mm:ss, output X/Y/Z-ECEF
positions</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><SPAN LANG="de-DE"><B>&gt;
rnx2rtkp -p 3 -f 1 -t -e 07590920.05o 30400920.05o 30400920.05n</B></SPAN></FONT></P>
<P LANG="de-DE" CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in">Example 4. Kinematic
Positioning, Instantaneous AR, validation threshold=2, comma
separator</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>&gt;
rnx2rtkp -i -v 2 -s , 07590920.05o 30400920.05o 30400920.05n</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<H2 CLASS="western" STYLE="page-break-before: always"><A NAME="__RefHeading__24413_755379278"></A><A NAME="_Toc352540070"></A><A NAME="_Toc240041976"></A><A NAME="_Toc239994142"></A><A NAME="_Toc239934882"></A><A NAME="_Toc239934769"></A>
A.3	POS2KML</H2>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=2><B>SYNOPSIS</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>pos2kml
[option ...] file [...]</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=2><B>DESCRIPTION</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">Read position file(s)
and convert it to Google Earth KML file. Each line in the input file
shall contain fields of time, position fields
(Latitude/Longitude/Height or X/Y/Z-ECEF), and Quality flag (option).
The line started with '%', '#', ';' is treated as comment. Command
options are as follows. ([]:default)</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=2><B>OPTIONS</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>-h
       print help</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>-o
file   output file [infile + .kml]</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>-c
color  track color</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">         
<FONT FACE="Courier New, serif"><B>(0:off,1:white,2:green,3:orange,4:red,5:yellow)
[5]</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>-p
color  point color</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">         
<FONT FACE="Courier New, serif"><B>(0:off,1:white,2:green,3:orange,4:red,5:by
qflag) [5]</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>-a
       output altitude information [off]</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>-ag
      output geodetic altitude [off]</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>-tg
      output time stamp of gpst [off]</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>-tu
      output time stamp of utc [gpst]</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>-i
tint   output time interval (s) (0:all) [0]</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>-q
qflg   output q-flags (0:all) [0]</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>-f
n e h  add north/east/height offset to position (m) [0 0 0]</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<H2 CLASS="western" STYLE="page-break-before: always"><A NAME="__RefHeading__24415_755379278"></A><A NAME="_Toc352540071"></A><A NAME="_Toc240041977"></A><A NAME="_Toc239994143"></A><A NAME="_Toc239934883"></A><A NAME="_Toc239934770"></A>
A.4	CONVBIN</H2>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=2><B>SYNOPSIS</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>convbin
[-ts y/m/d h:m:s] [-te y/m/d h:m:s] [-ti tint] [-r format] [-ro opts]</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">        <FONT FACE="Courier New, serif"><B>[-f
freq] [-hc comment] [-hm marker] [-hn markno] [-ht marktype]</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">        <FONT FACE="Courier New, serif"><B>[-ho
observ] [-hr rec] [-ha ant] [-hp pos] [-hd delta] [-v ver] [-od]</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">        <FONT FACE="Courier New, serif"><B>[-os]
[-x sat] [-y sys] [-d dir] [-c satid] [-o ofile] [-n nfile]</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">        <FONT FACE="Courier New, serif"><B>[-g
gfile] [-h hfile] [-q qfile] [-s sfile] file</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=2><B>DESCRIPTION</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">Convert RTCM, receiver
raw data log and RINEX file to RINEX and SBAS/LEX message file. SBAS
message file complies with RTKLIB SBAS/LEX message format. It
supports the following messages or files.</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>RTCM
2                : Type 1, 3, 9, 14, 16, 17, 18, 19, 22</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>RTCM
3                : Type 1002, 1004, 1005, 1006, 1010, 1012, 1019,
1020</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">                       
<FONT FACE="Courier New, serif"><B>Type 1071-1127 (MSM except for
compact msg)</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>NovAtel
OEMV/4/6,OEMStar: RANGECMPB, RANGEB, RAWEPHEMB, IONUTCB,
RAWWASSFRAMEB</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>NovAtel
OEM3          : RGEB, REGD, REPB, FRMB, IONB, UTCB</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>u-blox
LEA-4T/5T/6T   : RXM-RAW, RXM-SFRB</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>NovAtel
Superstar II  : ID#20, ID#21, ID#22, ID#23, ID#67</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>Hemisphere
           : BIN76, BIN80, BIN94, BIN95, BIN96</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>SkyTraq
S1315F        : msg0xDD, msg0xE0, msg0xDC</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>GW10
                 : msg0x08, msg0x03, msg0x27, msg0x20</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>Javad
                : [R*],[r*],[*R],[*r],[P*],[p*],[*P],[*p],[D*],[*d],</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">                       
<FONT FACE="Courier New, serif"><B>[E*],[*E],[F*],[TC],[GE],[NE],[EN],[QE],[UO],[IO],</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">                       
<FONT FACE="Courier New, serif"><B>[WD]</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>NVS
                  : NVS NV08C BINR</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>BINEX
                : big-endian, regular CRC, forward record (0xE2)</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">                       
<FONT FACE="Courier New, serif"><B>0x01-01,0x01-02,0x01-03,0x01-04,0x01-06,0x7f-05</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>RINEX
                : OBS, NAV, GNAV, HNAV, LNAV, QNAV</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=2><B>OPTIONS</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">    <FONT FACE="Courier New, serif"><B>file
     input receiver binary log file</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">    <FONT FACE="Courier New, serif"><B>-ts
y/m/d h:m:s  start time [all]</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">    <FONT FACE="Courier New, serif"><B>-te
y/m/d h:m:s  end time [all]</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">    <FONT FACE="Courier New, serif"><B>-tr
y/m/d h:m:s  approximated time for rtcm messages</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">    <FONT FACE="Courier New, serif"><B>-ti
tint  observation data interval (s) [all]</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">    <FONT FACE="Courier New, serif"><B>-r
format log format type</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">              <FONT FACE="Courier New, serif"><B>rtcm2=
RTCM 2</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">              <FONT FACE="Courier New, serif"><B>rtcm3=
RTCM 3</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">              <FONT FACE="Courier New, serif"><B>nov
 = NovAtel OEMV/4/6,OEMStar</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">              <FONT FACE="Courier New, serif"><B>oem3
= NovAtel OEM3</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">              <FONT FACE="Courier New, serif"><B>ubx
 = ublox LEA-4T/5T/6T</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">              <FONT FACE="Courier New, serif"><B>ss2
 = NovAtel Superstar II</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">              <FONT FACE="Courier New, serif"><B>hemis=
Hemisphere Eclipse/Crescent</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">              <FONT FACE="Courier New, serif"><B>stq
 = SkyTraq S1315F</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">              <FONT FACE="Courier New, serif"><B>javad=
Javad</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">              <FONT FACE="Courier New, serif"><B>nvs
 = NVS BINR</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">              <FONT FACE="Courier New, serif"><B>binex=
BINEX</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">              <FONT FACE="Courier New, serif"><B>rinex=
RINEX</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">    <FONT FACE="Courier New, serif"><B>-ro
opt   receiver options</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">    <FONT FACE="Courier New, serif"><B>-f
freq   number of frequencies [2]</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">    <FONT FACE="Courier New, serif"><B>-hc
comment  rinex header: comment line</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">    <FONT FACE="Courier New, serif"><B>-hm
marker   rinex header: marker name</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">    <FONT FACE="Courier New, serif"><B>-hn
markno   rinex header: marker number</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">    <FONT FACE="Courier New, serif"><B>-ht
marktype rinex header: marker type</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">    <FONT FACE="Courier New, serif"><B>-ho
observ   rinex header: observer name and agency separated by /</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">    <FONT FACE="Courier New, serif"><B>-hr
rec      rinex header: receiver number, type and version separated by
/</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">    <FONT FACE="Courier New, serif"><B>-ha
ant      rinex header: antenna number and type separated by /</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">    <FONT FACE="Courier New, serif"><B>-hp
pos      rinex header: approx position x/y/z separated by /</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">    <FONT FACE="Courier New, serif"><B>-hd
delta    rinex header: antenna delta h/e/n separated by /</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">    <FONT FACE="Courier New, serif"><B>-v
ver    rinex version [2.11]</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">    <FONT FACE="Courier New, serif"><B>-od
      include doppler frequency in rinex obs [off]</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">    <FONT FACE="Courier New, serif"><B>-os
      include snr in rinex obs [off]</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">    <FONT FACE="Courier New, serif"><B>-oi
      include iono correction in rinex nav header [off]</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">    <FONT FACE="Courier New, serif"><B>-ot
      include time correction in rinex nav header [off]</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">    <FONT FACE="Courier New, serif"><B>-ol
      include leap seconds in rinex nav header [off]</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">    <FONT FACE="Courier New, serif"><B>-x
sat    exclude satellite</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">    <FONT FACE="Courier New, serif"><B>-y
sys    exclude systems (G:GPS,R:GLO,E:Galileo,J:QZSS,S:SBAS,C:BeiDou)</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">    <FONT FACE="Courier New, serif"><B>-d
dir    output directory [same as input file]</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">    <FONT FACE="Courier New, serif"><B>-c
staid  use RINEX file name convention with staid [off]</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">    <FONT FACE="Courier New, serif"><B>-o
ofile  output RINEX OBS file</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">    <FONT FACE="Courier New, serif"><B>-n
nfile  output RINEX NAV file</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">    <FONT FACE="Courier New, serif"><B>-g
gfile  output RINEX GNAV file</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">    <FONT FACE="Courier New, serif"><B>-h
hfile  output RINEX HNAV file</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">    <FONT FACE="Courier New, serif"><B>-q
qfile  output RINEX QNAV file</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">    <FONT FACE="Courier New, serif"><B>-l
lfile  output RINEX LNAV file</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">    <FONT FACE="Courier New, serif"><B>-s
sfile  output SBAS message file</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in">If any output file
specified, default output files (<FONT FACE="Courier New, serif"><B>&lt;file&gt;.obs,
&lt;file&gt;.nav, &lt;file&gt;.gnav, &lt;file&gt;.hnav, &lt;file&gt;.qnav,
&lt;file&gt;.lnav and &lt;file&gt;.sbs</B></FONT>) are used.</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in">If receiver type is not
specified, type is recognized by the input file extension as follows.</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in">    <FONT FACE="Courier New, serif"><B>*.rtcm2
   RTCM 2</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">    <FONT FACE="Courier New, serif"><B>*.rtcm3
   RTCM 3</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">    <FONT FACE="Courier New, serif"><B>*.gps
     NovAtel OEMV/4/6,OEMStar</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">    <FONT FACE="Courier New, serif"><B>*.ubx
     u-blox LEA-4T/5T/6T</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">    <FONT FACE="Courier New, serif"><B>*.log
     NovAtel Superstar II</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">    <FONT FACE="Courier New, serif"><B>*.bin
     Hemisphere Eclipse/Crescent</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">    <FONT FACE="Courier New, serif"><B>*.stq
     SkyTraq S1315F</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">    <FONT FACE="Courier New, serif"><B>*.jps
     Javad</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">    <FONT FACE="Courier New, serif"><B>*.bnx,*binex
BINEX</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">    <FONT FACE="Courier New, serif"><B>*.obs,*.*o
RINEX OBS</B></FONT></P>
<H2 CLASS="western" STYLE="page-break-before: always"><A NAME="__RefHeading__24417_755379278"></A><A NAME="_Toc352540072"></A>
A.5	STR2STR</H2>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=2><B>SYNOPSIS</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>str2str
-in stream[#...] -out stream[#...] [-out stream[#...]...] [options]</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=2><B>DESCRIPTION</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">Input data from a
stream and divide and output them to multiple streams The input
stream can be serial, TCP client, TCP server, NTRIP client, or file.
The output stream can be serial, TCP client, TCP server, NTRIP
server, or file. <FONT FACE="Courier New, serif"><B>str2str</B></FONT>
is a resident type application. To stop it, type Ctrl-C in console if
run foreground or send signal SIGINT for background process. if run
foreground or send signal SIGINT for background process. if both of
the input stream and the output stream follow <FONT FACE="Courier New, serif"><B>#format</B></FONT>,
the format of input messages are converted to output. To specify the
output messages, use <FONT FACE="Courier New, serif"><B>-msg</B></FONT>
option.</P>
<P CLASS="western" STYLE="margin-bottom: 0in">Command options are as
follows.</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=2><B>OPTIONS</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>-in
 stream[#format] input  stream path and format</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>-out
stream[#format] output stream path and format</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>stream
path</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">   <FONT FACE="Courier New, serif"><B>serial
      : serial://port[:brate[:bsize[:parity[:stopb[:fctr]]]]]</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">   <FONT FACE="Courier New, serif"><B>tcp
server   : tcpsvr://:port</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">   <FONT FACE="Courier New, serif"><B>tcp
client   : tcpcli://addr[:port]</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">   <FONT FACE="Courier New, serif"><B>ntrip
client : ntrip://[user[:passwd]@]addr[:port][/mntpnt]</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">   <FONT FACE="Courier New, serif"><B>ntrip
server : ntrips://[:passwd@]addr[:port][/mntpnt[:str]] (only out)</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">   <FONT FACE="Courier New, serif"><B>file
        : [file://]path[::T][::+start][::xseppd][::S=swap]</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>format</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">   <FONT FACE="Courier New, serif"><B>rtcm2
       : RTCM 2 (only in)</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">   <FONT FACE="Courier New, serif"><B>rtcm3
       : RTCM 3 (in and out)</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">   <FONT FACE="Courier New, serif"><B>nov
         : NovAtel OEMV/4/6,OEMStar (only in)</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">   <FONT FACE="Courier New, serif"><B>oem3
        : NovAtel OEM3 (only in)</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">   <FONT FACE="Courier New, serif"><B>ubx
         : ublox LEA-4T/5T/6T (only in)</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">   <FONT FACE="Courier New, serif"><B>ss2
         : NovAtel Superstar II (only in)</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">   <FONT FACE="Courier New, serif"><B>hemis
       : Hemisphere Eclipse/Crescent (only in)</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">   <FONT FACE="Courier New, serif"><B>stq
         : SkyTraq S1315F (only in)</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">   <FONT FACE="Courier New, serif"><B>javad
       : Javad (only in)</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">   <FONT FACE="Courier New, serif"><B>nvs
         : NVS BINR (only in)</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">   <FONT FACE="Courier New, serif"><B>binex
       : BINEX (only in)</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>-msg
type[(tint)][,type[(tint)]...]</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in">                  <FONT FACE="Courier New, serif"><B>rtcm
message types and output intervals (s)</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>-sta
sta          station id</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>-opt
opt          receiver dependent options</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>-s
 msec          timeout time (ms) [10000]</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>-r
 msec          reconnect interval (ms) [10000]</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>-n
 msec          nmea request cycle (m) [0]</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>-f
 sec           file swap margin (s) [30]</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>-c
 file          receiver commands file [no]</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>-p
 lat lon hgt   station position (latitude/longitude/height) (deg,m)</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>-l
 local_dir     ftp/http local directory []</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>-x
 proxy_addr    http/ntrip proxy address [no]</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>-t
 level         trace level [0]</B></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>-h
               print help</B></FONT></P>
<H1 CLASS="western" STYLE="page-break-before: always"><A NAME="__RefHeading__24419_755379278"></A><A NAME="_Toc352540073"></A><A NAME="_Toc240041979"></A><A NAME="_Toc239994146"></A><A NAME="_Toc239934886"></A><A NAME="_Toc239934773"></A><A NAME="_Toc239994144"></A><A NAME="_Toc239934884"></A><A NAME="_Toc239934771"></A>
Appendix B	File Formats</H1>
<H2 CLASS="western"><A NAME="__RefHeading__24421_755379278"></A><A NAME="_Toc352540074"></A><A NAME="_Toc240041980"></A><A NAME="_Toc239994147"></A><A NAME="_Toc239934887"></A><A NAME="_Toc239934774"></A>
B.1	Positioning Solution File</H2>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=2><B>DESCRIPTION</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in">A positioning solution
file is just a text file as output of RTKNAVI or RTKPOST. The file is
separated to records or lines by CR/LF. Each records consists of
fields. The following table shows the format of the positioning
solution file.</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<TABLE WIDTH=581 BORDER=1 BORDERCOLOR="#00000a" CELLPADDING=7 CELLSPACING=1 FRAME=HSIDES RULES=ROWS>
	<COL WIDTH=19>
	<COL WIDTH=80>
	<COL WIDTH=359>
	<COL WIDTH=63>
	<THEAD>
		<TR>
			<TD WIDTH=19 HEIGHT=12>
				<P CLASS="western" ALIGN=CENTER>No</P>
			</TD>
			<TD WIDTH=80>
				<P CLASS="western" ALIGN=CENTER>Record/Field</P>
			</TD>
			<TD WIDTH=359>
				<P CLASS="western" ALIGN=CENTER>Description</P>
			</TD>
			<TD WIDTH=63>
				<P CLASS="western" ALIGN=CENTER>Notes</P>
			</TD>
		</TR>
	</THEAD>
	<TBODY>
		<TR VALIGN=TOP>
			<TD WIDTH=19>
				<P CLASS="western">1</P>
			</TD>
			<TD WIDTH=80>
				<P CLASS="western">File header</P>
			</TD>
			<TD WIDTH=359>
				<P CLASS="western" STYLE="margin-bottom: 0in">The lines starting
				with &quot;<FONT FACE="Courier New, serif"><B>%</B></FONT>&quot;
				are header lines. The header lines</P>
				<P CLASS="western" STYLE="margin-bottom: 0in">contains some
				additional information or processing options as</P>
				<P CLASS="western" STYLE="margin-bottom: 0in">follows.</P>
				<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>%
				program</B></FONT> : program version</P>
				<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>%
				inp file</B></FONT> : Input file path</P>
				<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>%
				obs start</B></FONT>: Observation data start time in GPS time</P>
				<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>%
				obs end</B></FONT>: Observation data end time in GPS time</P>
				<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>%
				pos mode</B></FONT>: Positioning mode option</P>
				<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>%
				freqs</B></FONT>: Frequencies option</P>
				<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>%
				solution</B></FONT>: Solution type option</P>
				<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><SPAN LANG="da-DK"><B>%
				elev mask</B></SPAN></FONT><SPAN LANG="da-DK">: Elevation mask
				angle option</SPAN></P>
				<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><SPAN LANG="da-DK"><B>%
				snr mask</B></SPAN></FONT><SPAN LANG="da-DK">: SNR mask option</SPAN></P>
				<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>%
				ionos est</B></FONT>: Ionospheric parameter estimation option</P>
				<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>%
				tropos est</B></FONT>: Tropospheric parameters estimation option</P>
				<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>%
				amb res</B></FONT>: Integer ambiguity resolution options</P>
				<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>%
				val thres</B></FONT>: Integer ambiguity validation option</P>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>% ref pos</B></FONT>:
				position of the antenna of the base station</P>
			</TD>
			<TD WIDTH=63>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=19>
				<P CLASS="western">2</P>
			</TD>
			<TD WIDTH=80>
				<P CLASS="western">Field indicator</P>
			</TD>
			<TD WIDTH=359>
				<P CLASS="western" STYLE="margin-bottom: 0in">Field indicator
				starting with &quot;<FONT FACE="Courier New, serif"><B>%</B></FONT>&quot;
				line follows after File header.</P>
				<P CLASS="western" STYLE="margin-bottom: 0in">To recognize the
				field formats, RTKLIB uses these lines. Do not</P>
				<P CLASS="western">delete them.</P>
			</TD>
			<TD WIDTH=63>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=19>
				<P CLASS="western">3</P>
			</TD>
			<TD WIDTH=80>
				<P CLASS="western">Solution body</P>
			</TD>
			<TD WIDTH=359>
				<P CLASS="western" STYLE="margin-bottom: 0in">Solution body
				consists of the following fields.</P>
				<P CLASS="western">The field contents are varied according to the
				positioning options.</P>
			</TD>
			<TD WIDTH=63>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=19>
				<P CLASS="western">(1)</P>
			</TD>
			<TD WIDTH=80>
				<P CLASS="western">Time</P>
			</TD>
			<TD WIDTH=359>
				<P CLASS="western" STYLE="margin-bottom: 0in">The epoch time of
				the solution indicating the true receiver signal</P>
				<P CLASS="western" STYLE="margin-bottom: 0in">reception time (not
				indicates the time by receiver clock). The format</P>
				<P CLASS="western" STYLE="margin-bottom: 0in">is varied to the
				options.</P>
				<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
				</P>
				<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>yyyy/mm/dd
				HH:MM:SS.SSS </B></FONT>:</P>
				<P CLASS="western" STYLE="margin-bottom: 0in"> Calendar time in
				GPST, UTC or  JST,  the time system is indicated in</P>
				<P CLASS="western" STYLE="margin-bottom: 0in"> Field indicator</P>
				<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
				</P>
				<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>WWWW
				SSSSSSS.SSS </B></FONT>:</P>
				<P CLASS="western" STYLE="margin-bottom: 0in"> GPS week and TOW
				(time of week) in  seconds.</P>
				<P CLASS="western"><BR>
				</P>
			</TD>
			<TD WIDTH=63>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=19>
				<P CLASS="western">(2)</P>
			</TD>
			<TD WIDTH=80>
				<P CLASS="western">Receiver Position</P>
			</TD>
			<TD WIDTH=359>
				<P CLASS="western" STYLE="margin-bottom: 0in">The rover receive
				antenna or marker position estimated varied according to the
				positioning options.</P>
				<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
				</P>
				<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>+ddd.ddddddddd
				+ddd.dddddddd hhhh.hhhh</B></FONT> :</P>
				<P CLASS="western" STYLE="margin-bottom: 0in"> Latitude,
				longitude in degrees and height in m. Minus value means</P>
				<P CLASS="western" STYLE="margin-bottom: 0in"> south latitude or
				west longitude. The height indicates ellipsoidal or geodetic
				according to the positioning options.</P>
				<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
				</P>
				<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>+ddd
				mm ss.sss +ddd mm ss.sss hhhh.hhhh</B></FONT> :</P>
				<P CLASS="western" STYLE="margin-bottom: 0in"> Latitude,
				longitude in degree, minute and second and height in m.</P>
				<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
				</P>
				<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>+xxxxxxxxx.xxxx
				+yyyyyyyyy.yyyy +zzzzzzzz.zzzz</B></FONT> :</P>
				<P CLASS="western" STYLE="margin-bottom: 0in"> X/Y/Z components
				of ECEF frame in m.</P>
				<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
				</P>
				<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>+eeeeeeeee.eeee
				+nnnnnnnnn.nnnn +uuuuuuuuu.uuuu</B></FONT> :</P>
				<P CLASS="western" STYLE="margin-bottom: 0in"> E/N/U components
				of baseline vector in m. The local coordinate is</P>
				<P CLASS="western"> referenced to the rover position.</P>
			</TD>
			<TD WIDTH=63>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=19>
				<P CLASS="western">(3)</P>
			</TD>
			<TD WIDTH=80>
				<P CLASS="western" STYLE="margin-bottom: 0in">Quality flag</P>
				<P CLASS="western">(Q)</P>
			</TD>
			<TD WIDTH=359>
				<P CLASS="western" STYLE="margin-bottom: 0in">The flag which
				indicates the solution quality.</P>
				<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>1</B></FONT>
				: Fixed, solution by carrier-based relative positioning and the</P>
				<P CLASS="western" STYLE="margin-bottom: 0in"> integer ambiguity
				is properly resolved.</P>
				<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>2</B></FONT>
				: Float, solution by carrier-based relative positioning but the</P>
				<P CLASS="western" STYLE="margin-bottom: 0in"> integer ambiguity
				is not resolved.</P>
				<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>3</B></FONT>
				: Reserved</P>
				<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>4</B></FONT>
				: DGPS, solution by code-based DGPS solutions or single point</P>
				<P CLASS="western" STYLE="margin-bottom: 0in"> positioning with
				SBAS corrections</P>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>5</B></FONT>
				: Single, solution by single point positioning</P>
			</TD>
			<TD WIDTH=63>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=19>
				<P CLASS="western">(4)</P>
			</TD>
			<TD WIDTH=80>
				<P CLASS="western" STYLE="margin-bottom: 0in">Number of</P>
				<P CLASS="western" STYLE="margin-bottom: 0in">valid satellites</P>
				<P CLASS="western">(ns)</P>
			</TD>
			<TD WIDTH=359>
				<P CLASS="western">The number of valid satellites for solution
				estimation.</P>
			</TD>
			<TD WIDTH=63>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=19>
				<P CLASS="western">(5)</P>
			</TD>
			<TD WIDTH=80>
				<P CLASS="western" STYLE="margin-bottom: 0in">Standard deviations</P>
				<P CLASS="western" STYLE="margin-bottom: 0in">(sdn, sde, sdu,</P>
				<P CLASS="western" STYLE="margin-bottom: 0in"> sdne, sdeu,</P>
				<P CLASS="western"> sdun)</P>
			</TD>
			<TD WIDTH=359>
				<P CLASS="western" STYLE="margin-bottom: 0in">The estimated
				standard deviations of the solution assuming a priori error model
				and error parameters by the positioning options.</P>
				<P CLASS="western" STYLE="margin-bottom: 0in">The sdn, sde or sdu
				means N (north), E (east) or U (up)</P>
				<P CLASS="western" STYLE="margin-bottom: 0in">component of the
				standard deviations in m. The absolute value of sdne, sdeu or
				sdun means square root of the absolute value of NE, EU or UN
				component of the estimated covariance matrix. The sign</P>
				<P CLASS="western" STYLE="margin-bottom: 0in">represents the sign
				of the covariance. With all of the values, user can</P>
				<P CLASS="western">reconstruct the full covariance matrix.</P>
			</TD>
			<TD WIDTH=63>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=19>
				<P CLASS="western">(6)</P>
			</TD>
			<TD WIDTH=80>
				<P CLASS="western" STYLE="margin-bottom: 0in">Age of</P>
				<P CLASS="western" STYLE="margin-bottom: 0in">differential</P>
				<P CLASS="western">(age)</P>
			</TD>
			<TD WIDTH=359>
				<P CLASS="western">The time difference between the observation
				data epochs of the rover receiver and the base station in second.</P>
			</TD>
			<TD WIDTH=63>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=19>
				<P CLASS="western">(7)</P>
			</TD>
			<TD WIDTH=80>
				<P CLASS="western" STYLE="margin-bottom: 0in">Ratio factor</P>
				<P CLASS="western">(ratio)</P>
			</TD>
			<TD WIDTH=359>
				<P CLASS="western" STYLE="margin-bottom: 0in">The ratio factor of
				&quot;ratio-test&quot; for standard integer ambiguity</P>
				<P CLASS="western">validation strategy. The value means the ratio
				of the squared sum of the residuals with the second best integer
				vector to with the best integer vector.</P>
			</TD>
			<TD WIDTH=63>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
	</TBODY>
</TABLE>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=2><B>EXAMPLE</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>%
program   : RTKLIB ver.2.3.0b</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>%
inp file  : G:\rtklibtest\20090831\omre196a.09o</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>%
inp file  : G:\rtklibtest\20090831\tevc196a.09o</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><SPAN LANG="da-DK"><B>%
inp file  : G:\rtklibtest\20090831\omre196a.09n</B></SPAN></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>%
obs start : 2009/07/15 07:10:00.0 GPST (week1540 285000.0s)</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>%
obs end   : 2009/07/15 07:59:50.0 GPST (week1540 287990.0s)</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>%
pos mode  : kinematic</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>%
freqs     : L1+L2</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><SPAN LANG="da-DK"><B>%
solution  : forward</B></SPAN></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><SPAN LANG="da-DK"><B>%
elev mask : 15.0 deg</B></SPAN></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><SPAN LANG="da-DK"><B>%
snr mask  : 0.0 dBHz</B></SPAN></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>%
ionos est : on</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>%
tropo est : on</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>%
amb res   : continuous</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>%
val thres : 3.0</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>%
ref pos   : 32.574831620 -117.126551777   -28.1471</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>%</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>%
(lat/lon/height=WGS84/ellipsoidal,Q=1:fix,2:float,4:dgps,5:single,ns=#
of satellites)</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>%
 GPST                  latitude(deg) longitude(deg)  height(m)   Q 
ns   sdn(m)   sde(m)   sdu(m)  sdne(m)  sdeu(m)  sdun(m) age(s) 
ratio</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>2009/07/15
07:10:00.000   32.560273272 -116.953525346   118.6783   1  10  
0.0186   0.0202   0.0899  -0.0072   0.0089  -0.0249   0.00    4.5</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>2009/07/15
07:10:10.000   32.560273266 -116.953525340   118.6877   1  10  
0.0144   0.0154   0.0776  -0.0058   0.0082  -0.0199   0.00    5.3</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>2009/07/15
07:10:20.000   32.560273262 -116.953525365   118.6853   1  10  
0.0124   0.0131   0.0720  -0.0051   0.0078  -0.0173   0.00    5.3</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>2009/07/15
07:10:30.000   32.560273251 -116.953525345   118.6825   1  10  
0.0111   0.0117   0.0686  -0.0046   0.0075  -0.0157   0.00    5.6</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>2009/07/15
07:10:40.000   32.560273275 -116.953525412   118.6827   1  10  
0.0103   0.0108   0.0662  -0.0043   0.0073  -0.0146   0.00    4.7</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>2009/07/15
07:10:50.000   32.560273277 -116.953525429   118.6812   1  10  
0.0097   0.0102   0.0644  -0.0041   0.0071  -0.0138   0.00    4.1</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>2009/07/15
07:11:00.000   32.560273249 -116.953525449   118.6817   1  10  
0.0092   0.0097   0.0630  -0.0039   0.0069  -0.0132   0.00    4.2</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>2009/07/15
07:11:10.000   32.560273271 -116.953525464   118.6729   1  10  
0.0088   0.0093   0.0618  -0.0038   0.0067  -0.0127   0.00    5.2</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>2009/07/15
07:11:20.000   32.560273246 -116.953525468   118.6772   1  10  
0.0085   0.0089   0.0607  -0.0037   0.0066  -0.0123   0.00    6.1</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>2009/07/15
07:11:30.000   32.560273219 -116.953525461   118.6733   1  10  
0.0083   0.0087   0.0598  -0.0036   0.0065  -0.0119   0.00    7.9</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>2009/07/15
07:11:40.000   32.560273216 -116.953525478   118.6771   1  10  
0.0081   0.0085   0.0590  -0.0035   0.0064  -0.0117   0.00    9.0</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>2009/07/15
07:11:50.000   32.560273206 -116.953525489   118.6726   1  10  
0.0079   0.0083   0.0582  -0.0035   0.0062  -0.0114   0.00    8.6</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>2009/07/15
07:12:00.000   32.560273201 -116.953525497   118.6744   1  10  
0.0078   0.0081   0.0575  -0.0034   0.0061  -0.0112   0.00    7.5</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>2009/07/15
07:12:10.000   32.560273212 -116.953525455   118.6731   1  10  
0.0077   0.0080   0.0568  -0.0034   0.0060  -0.0110   0.00    7.9</B></FONT></FONT></P>
<H2 CLASS="western" STYLE="page-break-before: always"><A NAME="__RefHeading__24423_755379278"></A><A NAME="_Toc352540075"></A><A NAME="_Toc240041981"></A><A NAME="_Toc239994148"></A><A NAME="_Toc239934888"></A><A NAME="_Toc239934775"></A>
B.2	SBAS Log File</H2>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=2><B>DESCRIPTION</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in">A SBAS log file is
output of RTKCONV, that is a text file in which a line contains a
SBAS message captured by the GPS/GNSS receiver. The following table
shows the format of the SBAS log file.</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<TABLE WIDTH=581 BORDER=1 BORDERCOLOR="#00000a" CELLPADDING=7 CELLSPACING=1 FRAME=HSIDES RULES=ROWS>
	<COL WIDTH=19>
	<COL WIDTH=80>
	<COL WIDTH=359>
	<COL WIDTH=63>
	<THEAD>
		<TR>
			<TD WIDTH=19 HEIGHT=12>
				<P CLASS="western" ALIGN=CENTER>No</P>
			</TD>
			<TD WIDTH=80>
				<P CLASS="western" ALIGN=CENTER>Record/Field</P>
			</TD>
			<TD WIDTH=359>
				<P CLASS="western" ALIGN=CENTER>Description</P>
			</TD>
			<TD WIDTH=63>
				<P CLASS="western" ALIGN=CENTER>Notes</P>
			</TD>
		</TR>
	</THEAD>
	<TBODY>
		<TR VALIGN=TOP>
			<TD WIDTH=19>
				<P CLASS="western">1</P>
			</TD>
			<TD WIDTH=80>
				<P CLASS="western">SBAS messages</P>
			</TD>
			<TD WIDTH=359>
				<P CLASS="western" STYLE="margin-bottom: 0in">A line contains a
				SBAS navigation data frame, which consists of the</P>
				<P CLASS="western">following fields.</P>
			</TD>
			<TD WIDTH=63>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=19>
				<P CLASS="western">(1)</P>
			</TD>
			<TD WIDTH=80>
				<P CLASS="western" STYLE="margin-bottom: 0in">GPS week</P>
				<P CLASS="western">number</P>
			</TD>
			<TD WIDTH=359>
				<P CLASS="western">GPS week number of SBAS navigation data frame.</P>
			</TD>
			<TD WIDTH=63>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=19>
				<P CLASS="western">(2)</P>
			</TD>
			<TD WIDTH=80>
				<P CLASS="western">Time of week</P>
			</TD>
			<TD WIDTH=359>
				<P CLASS="western" STYLE="margin-bottom: 0in">Time of week of
				SBAS navigation data frame in seconds.</P>
				<P CLASS="western"><BR>
				</P>
			</TD>
			<TD WIDTH=63>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=19>
				<P CLASS="western">(3)</P>
			</TD>
			<TD WIDTH=80>
				<P CLASS="western">PRN number</P>
			</TD>
			<TD WIDTH=359>
				<P CLASS="western" STYLE="margin-bottom: 0in">PRN number of SBAS
				satellite transmitting the navigation data</P>
				<P CLASS="western"><BR>
				</P>
			</TD>
			<TD WIDTH=63>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=19>
				<P CLASS="western">(4)</P>
			</TD>
			<TD WIDTH=80>
				<P CLASS="western">Message type</P>
			</TD>
			<TD WIDTH=359>
				<P CLASS="western" STYLE="margin-bottom: 0in">The type ID of the
				SBAS message in the frame (0 - 63). Refer SBAS</P>
				<P CLASS="western" STYLE="margin-bottom: 0in">specifications for
				details:</P>
				<P CLASS="western" STYLE="margin-bottom: 0in">RTCA/DO-229C,
				Minimum operational performance standards for</P>
				<P CLASS="western" STYLE="margin-bottom: 0in">Global Positioning
				System/Wide Area Augmentation system</P>
				<P CLASS="western">airborne equipment</P>
			</TD>
			<TD WIDTH=63>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=19>
				<P CLASS="western">(5)</P>
			</TD>
			<TD WIDTH=80>
				<P CLASS="western">Separator</P>
			</TD>
			<TD WIDTH=359>
				<P CLASS="western" STYLE="margin-bottom: 0in"> <FONT FACE="Courier New, serif"><B>:</B></FONT>
								</P>
				<P CLASS="western"><BR>
				</P>
			</TD>
			<TD WIDTH=63>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=19>
				<P CLASS="western">(6)</P>
			</TD>
			<TD WIDTH=80>
				<P CLASS="western">SBAS message</P>
			</TD>
			<TD WIDTH=359>
				<P CLASS="western" STYLE="margin-bottom: 0in">Hexadecimal dump of
				a 226-bit SBAS message without 24-bit</P>
				<P CLASS="western" STYLE="margin-bottom: 0in">parity field. The
				message tail is 0-padded to align to 8-bit boundary.</P>
				<P CLASS="western">Refer SBAS specifications for the detailed
				message format.</P>
			</TD>
			<TD WIDTH=63>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
	</TBODY>
</TABLE>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=2><B>EXAMPLE</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>1471
349007 137 25 :
C666A0A7F1FE6000027F80000003468000000000000000000000000000</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>1471
349007 129 25 :
C666A0A7F4FE6004047F80000003468000000000000000000000000000</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>1471
349008 129  4 :
53109FFFFF5FFDFFDFFDFFFFC7FA9FFDFFDFFDFFDFFF9BBBBB33FFFFC0</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>1471
349008 137  4 :
53129FFC001FFDFFDFFDFFFFA0009FFDFFDFFDFFDFFF9BBBBB33FFFFC0</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>1471
349009 137  3 :
9A0C9FFDFFDFFFFFDFFC017FF9FFDFFC009FFC015FFFBB97B9BB9FBB80</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>1471
349009 129  2 :
9A0A9FFFFC9FFFFE9FFDFFDFFDFFDFFDFFFFF7F93FFBE79BBBBBB9FA00</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>1471
349010 137  2 :
C60A9FFFFD1FFFFFDFFDFFDFFDFFDFFDFFC003F88003E79FBBFBB9FA00</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>1471
349010 129  3 :
C60E9FFDFFDFFFFE9FFC007FEDFFDFFFFFDFFFFFDFFFBB97B9BB9FBB80</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>1471
349011 137 26 :
536A0029E0EF0FF05F829C11C076033015A09D047037C1DE14F08FE000</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>1471
349011 129 26 :
536A0821A0DD05E82B813E0EF0F7897C27C12E08683B419C0BE057E000</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>1471
349012 137 28 :
9A723440E44E810029FF1F1F379C0BC35D4BE2B8078F15903253960200</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>1471
349012 129 28 :
9A722CB5D8739087B46B107DA8D9E828694B55F843782100AF146AD980</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>1471
349013 129  9 :
C62434198D3F5D92BA855704800236DFE84FE06FFA47FE7FF0008E0240</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>1471
349013 137  9 :
C6260C198D32310732404C1D40183CDFD187C8F3FF7FFD800FF7D6BE40</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>1471
349014 129  4 :
53119FFFFF9FFDFFDFFDFFFFD3FA5FFDFFDFFDFFDFFF9BBBBB33FFFFC0</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>1471
349014 137  4 :
53109FFC005FFDFFDFFDFFFFAFFFDFFDFFDFFDFFDFFF9BBBBB33FFFFC0</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>1471
349015 129  2 :
9A089FFFFC5FFFFEDFFDFFDFFDFFDFFDFFFFFBF8FFFFE79BBBBBB9FA00</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>1471
349015 137  3 :
9A0D9FFDFFDFFFFF9FFC017FFDFFDFFC00DFFC015FFFBB97B9BB9FBB80</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>1471
349016 137  2 :
C6089FFFFD5FFC001FFDFFDFFDFFDFFDFFFFFFF8BFFFE79FBBFBB9FA00</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>1471
349016 129  3 :
C60C9FFDFFDFFFFE5FFC007FF1FFDFFC001FFFFFDFFFBB97B9BB9FBB80</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>1471
349017 137 25 :
5366587803FE3FF0010080FFFF835E8000000000000000000000000000</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>1471
349017 129 25 :
5366587FFDFEDFF40400800000035E8000000000000000000000000000</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>1471
349018 129 63 :
9AFC000000000000000000000000000000000000000000000000000000</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>1471
349018 137 63 :
9AFC000000000000000000000000000000000000000000000000000000</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>1471
349019 129 26 :
C66A0C53E26F09704781DC0DE06702FC19E1EF09F047821C0EF05FE000</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>1471
349019 137 26 :
C66A0431E17E0A704741F80DC05E827815C0EF09F877C2FC15E096E000</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>1471
349020 137  4 :
53119FFC001FFDFFDFFDFFFF9C001FFDFFDFFDFFDFFF9BBBBB33FFFFC0</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>1471
349020 129  4 :
53129FFFFF5FFDFFDFFDFFFFC3FA9FFDFFDFFDFFDFFF9BBBBB33FFFFC0</B></FONT></FONT></P>
<H2 CLASS="western" STYLE="page-break-before: always"><A NAME="__RefHeading__24425_755379278"></A><A NAME="_Toc240041982"></A><A NAME="_Toc239994149"></A><A NAME="_Toc239934889"></A><A NAME="_Toc239934776"></A><A NAME="_Toc352540076"></A>
B.3	Solution Status File</H2>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=2><B>DESCRIPTION</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in">A solution status file
is output of RTKNAVI or RTKPOST, that is a text file which contains
the internal status of the positioning process. The internal status
include estimated states of Kalman filter and residuals of
measurements to analyze the solution quality. The following table
shows the format of the solution status file.</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<TABLE WIDTH=581 BORDER=1 BORDERCOLOR="#00000a" CELLPADDING=7 CELLSPACING=1 FRAME=HSIDES RULES=ROWS>
	<COL WIDTH=19>
	<COL WIDTH=80>
	<COL WIDTH=359>
	<COL WIDTH=63>
	<THEAD>
		<TR>
			<TD WIDTH=19 HEIGHT=12>
				<P CLASS="western" ALIGN=CENTER>No</P>
			</TD>
			<TD WIDTH=80>
				<P CLASS="western" ALIGN=CENTER>Record/Field</P>
			</TD>
			<TD WIDTH=359>
				<P CLASS="western" ALIGN=CENTER>Description</P>
			</TD>
			<TD WIDTH=63>
				<P CLASS="western" ALIGN=CENTER>Notes</P>
			</TD>
		</TR>
	</THEAD>
	<TBODY>
		<TR VALIGN=TOP>
			<TD WIDTH=19>
				<P CLASS="western">1</P>
			</TD>
			<TD WIDTH=80>
				<P CLASS="western">Position States</P>
			</TD>
			<TD WIDTH=359>
				<P CLASS="western" STYLE="margin-bottom: 0in">Estimated rover
				position in the filter. The format of a record is as follows.</P>
				<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
				</P>
				<P CLASS="western" STYLE="margin-bottom: 0in">$POS,week,tow,stat,posx,posy,posz,posxf,posyf,poszf</P>
				<P CLASS="western" STYLE="margin-bottom: 0in">          week/tow
				: gps week no/time of week (s)</P>
				<P CLASS="western" STYLE="margin-bottom: 0in">          stat    
				: solution status</P>
				<P CLASS="western" STYLE="margin-bottom: 0in">         
				posx/posy/posz    : position x/y/z ecef (m) float</P>
				<P CLASS="western">          posxf/posyf/poszf : position x/y/z
				ecef (m) fixed</P>
			</TD>
			<TD WIDTH=63>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=19>
				<P CLASS="western">2</P>
			</TD>
			<TD WIDTH=80>
				<P CLASS="western" STYLE="margin-bottom: 0in">Velocity/</P>
				<P CLASS="western">Acceleration States</P>
			</TD>
			<TD WIDTH=359>
				<P CLASS="western" STYLE="margin-bottom: 0in">Estimated rover
				velocity and acceleration in the filter. The format of a record
				is as follows.</P>
				<P CLASS="western" STYLE="margin-bottom: 0in"> 
				$VELACC,week,tow,stat,vele,veln,velu,acce,accn,accu,velef,velnf,\</P>
				<P CLASS="western" STYLE="margin-bottom: 0in">
				veluf,accef,accnf,accuf</P>
				<P CLASS="western" STYLE="margin-bottom: 0in">          week/tow
				: gps week no/time of week (s)</P>
				<P CLASS="western" STYLE="margin-bottom: 0in">          stat    
				: solution status</P>
				<P CLASS="western" STYLE="margin-bottom: 0in">         
				vele/veln/velu    : velocity e/n/u (m/s) float</P>
				<P CLASS="western" STYLE="margin-bottom: 0in">         
				acce/accn/accu    : acceleration e/n/u (m/s^2) float</P>
				<P CLASS="western" STYLE="margin-bottom: 0in">         
				velef/velnf/veluf : velocity e/n/u (m/s) fixed</P>
				<P CLASS="western">          accef/accnf/accuf : acceleration
				e/n/u (m/s^2) fixed</P>
			</TD>
			<TD WIDTH=63>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=19>
				<P CLASS="western">3</P>
			</TD>
			<TD WIDTH=80>
				<P CLASS="western" STYLE="margin-bottom: 0in">Receiver</P>
				<P CLASS="western" STYLE="margin-bottom: 0in">Clock-bias</P>
				<P CLASS="western">States</P>
			</TD>
			<TD WIDTH=359>
				<P CLASS="western" STYLE="margin-bottom: 0in">Estimated receiver
				clock bias parameters. The format of a record is as follows.</P>
				<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
				</P>
				<P CLASS="western" STYLE="margin-bottom: 0in">$CLK,week,tow,stat,rcv,clk1,clk2,clk3,clk4</P>
				<P CLASS="western" STYLE="margin-bottom: 0in">          week/tow
				: gps week no/time of week (s)</P>
				<P CLASS="western" STYLE="margin-bottom: 0in">          <SPAN LANG="da-DK">stat
				    : solution status</SPAN></P>
				<P CLASS="western" STYLE="margin-bottom: 0in">          <SPAN LANG="da-DK">rcv
				     : </SPAN>receiver (1:rover,2:base station)</P>
				<P CLASS="western" STYLE="margin-bottom: 0in">          clk1    :
				receiver clock bias GPS (ns)</P>
				<P CLASS="western" STYLE="margin-bottom: 0in">          clk2    :
				receiver clock bias GLONASS (ns)</P>
				<P CLASS="western" STYLE="margin-bottom: 0in">          clk3    :
				reserved</P>
				<P CLASS="western">          clk4    : reserved</P>
			</TD>
			<TD WIDTH=63>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=19>
				<P CLASS="western">4</P>
			</TD>
			<TD WIDTH=80>
				<P CLASS="western">Ionosphere Parameter States</P>
			</TD>
			<TD WIDTH=359>
				<P CLASS="western" STYLE="margin-bottom: 0in">Estimated
				ionosphere parameter (vertical L1 ionosphere delay difference).
				The format of a record is as follows.</P>
				<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
				</P>
				<P CLASS="western" STYLE="margin-bottom: 0in">$ION,week,tow,stat,sat,az,el,ion,ion-fixed</P>
				<P CLASS="western" STYLE="margin-bottom: 0in">          week/tow
				: gps week no/time of week (s)</P>
				<P CLASS="western" STYLE="margin-bottom: 0in">          <SPAN LANG="da-DK">stat
				    : solution status</SPAN></P>
				<P CLASS="western" STYLE="margin-bottom: 0in">          <SPAN LANG="da-DK">sat
				     : satellite id</SPAN></P>
				<P CLASS="western" STYLE="margin-bottom: 0in">          az/el   
				: azimuth/elevation angle(deg)</P>
				<P CLASS="western" STYLE="margin-bottom: 0in">          ion     
				: vertical ionospheric delay L1 (m) float</P>
				<P CLASS="western">          ion-fixed: vertical ionospheric
				delay L1 (m) fixed</P>
			</TD>
			<TD WIDTH=63>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=19>
				<P CLASS="western">5</P>
			</TD>
			<TD WIDTH=80>
				<P CLASS="western">Troposphere Parameter States</P>
			</TD>
			<TD WIDTH=359>
				<P CLASS="western" STYLE="margin-bottom: 0in">Estimated
				troposphere parameter (vertical troposphere delay residual). The
				format of a record is as follows.</P>
				<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
				</P>
				<P CLASS="western" STYLE="margin-bottom: 0in">$TROP,week,tow,stat,rcv,ztd,ztdf</P>
				<P CLASS="western" STYLE="margin-bottom: 0in">          week/tow
				: gps week no/time of week (s)</P>
				<P CLASS="western" STYLE="margin-bottom: 0in">          stat    
				: solution status</P>
				<P CLASS="western" STYLE="margin-bottom: 0in">          rcv     
				: receiver (1:rover,2:base station)</P>
				<P CLASS="western" STYLE="margin-bottom: 0in">          ztd     
				: zenith total delay (m) float</P>
				<P CLASS="western">          ztdf     : zenith total delay (m)
				fixed</P>
			</TD>
			<TD WIDTH=63>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=19>
				<P CLASS="western">6</P>
			</TD>
			<TD WIDTH=80>
				<P CLASS="western" STYLE="margin-bottom: 0in">Receiver H/W</P>
				<P CLASS="western">bias States</P>
			</TD>
			<TD WIDTH=359>
				<P CLASS="western" STYLE="margin-bottom: 0in">Estimated GLONASS
				receiver H/W bias difference. The format of a record is as
				follows.</P>
				<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
				</P>
				<P CLASS="western" STYLE="margin-bottom: 0in">
				$HWBIAS,week,tow,stat,frq,bias,biasf</P>
				<P CLASS="western" STYLE="margin-bottom: 0in">          week/tow
				: gps week no/time of week (s)</P>
				<P CLASS="western" STYLE="margin-bottom: 0in">          stat    
				: solution status</P>
				<P CLASS="western" STYLE="margin-bottom: 0in">          frq     
				: frequency (1:L1,2:L2,3:L5,...)</P>
				<P CLASS="western" STYLE="margin-bottom: 0in">          bias    
				: h/w bias coefficient (m/MHz) float</P>
				<P CLASS="western">          biasf    : h/w bias coefficient
				(m/MHz) fixed</P>
			</TD>
			<TD WIDTH=63>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=19>
				<P CLASS="western">7</P>
			</TD>
			<TD WIDTH=80>
				<P CLASS="western">Residuals</P>
			</TD>
			<TD WIDTH=359>
				<P CLASS="western" STYLE="margin-bottom: 0in">Residuals of
				pseudorange and carrier-phase observables. The format of a record
				is as follows.</P>
				<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
				</P>
				<P CLASS="western" STYLE="margin-bottom: 0in">$SAT,week,tow,sat,frq,az,el,resp,resc,vsat,snr,fix,slip,lock,outc,\</P>
				<P CLASS="western" STYLE="margin-bottom: 0in"> slipc,rejc</P>
				<P CLASS="western" STYLE="margin-bottom: 0in">          week/tow
				: gps week no/time of week (s)</P>
				<P CLASS="western" STYLE="margin-bottom: 0in">          sat/frq 
				: satellite id/frequency (1:L1,2:L2,3:L5,...)</P>
				<P CLASS="western" STYLE="margin-bottom: 0in">          az/el   
				: azimuth/elevation angle (deg)</P>
				<P CLASS="western" STYLE="margin-bottom: 0in">          resp    
				: pseudorange residual (m)</P>
				<P CLASS="western" STYLE="margin-bottom: 0in">          resc    
				: carrier-phase residual (m)</P>
				<P CLASS="western" STYLE="margin-bottom: 0in">          <SPAN LANG="da-DK">vsat
				    : valid data flag (0:invalid,1:valid)</SPAN></P>
				<P CLASS="western" STYLE="margin-bottom: 0in">          snr     
				: signal strength (dbHz)</P>
				<P CLASS="western" STYLE="margin-bottom: 0in">          fix     
				: ambiguity flag  (0:no data,1:float,2:fixed,3:hold)</P>
				<P CLASS="western" STYLE="margin-bottom: 0in">          slip    
				: cycle-slip flag (bit1:slip,bit2:parity unknown)</P>
				<P CLASS="western" STYLE="margin-bottom: 0in">          lock    
				: carrier-lock count</P>
				<P CLASS="western" STYLE="margin-bottom: 0in">          outc    
				: data outage count</P>
				<P CLASS="western" STYLE="margin-bottom: 0in">          slipc   
				: cycle-slip count</P>
				<P CLASS="western">          rejc     : data reject (outlier)
				count</P>
			</TD>
			<TD WIDTH=63>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
	</TBODY>
</TABLE>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=2><B>EXAMPLE</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT COLOR="#000000"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>$POS,1557,432000.000,2,-3869295.9628,3436570.2567,3717367.6546,0.0000,0.0000,0.0000</B></FONT></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT COLOR="#000000"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>$HWBIAS,1557,432000.000,2,1,-0.3503,0.0000</B></FONT></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT COLOR="#000000"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>$HWBIAS,1557,432000.000,2,2,0.0108,0.0000</B></FONT></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT COLOR="#000000"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>$SAT,1557,432000.000,3,1,253.2,64.3,0.3219,-0.0006,1,48,1,1,1,0,1,0</B></FONT></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT COLOR="#000000"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><SPAN LANG="da-DK"><B>$SAT,1557,432000.000,3,2,253.2,64.3,-0.0629,-0.0006,1,33,1,1,1,0,1,0</B></SPAN></FONT></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT COLOR="#000000"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><SPAN LANG="da-DK"><B>$SAT,1557,432000.000,13,1,298.4,24.1,-0.6732,0.0003,1,42,1,1,1,0,1,0</B></SPAN></FONT></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT COLOR="#000000"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><SPAN LANG="da-DK"><B>$SAT,1557,432000.000,13,2,298.4,24.1,0.8081,0.0003,1,17,1,1,1,0,1,0</B></SPAN></FONT></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT COLOR="#000000"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><SPAN LANG="da-DK"><B>$SAT,1557,432000.000,16,1,42.0,59.5,0.5037,-0.0005,1,47,1,1,1,0,1,0</B></SPAN></FONT></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT COLOR="#000000"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><SPAN LANG="da-DK"><B>$SAT,1557,432000.000,16,2,42.0,59.5,-0.5170,-0.0005,1,30,1,1,1,0,1,0</B></SPAN></FONT></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT COLOR="#000000"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><SPAN LANG="da-DK"><B>$SAT,1557,432000.000,19,1,229.8,39.0,-0.1948,-0.0003,1,44,1,0,1,0,0,0</B></SPAN></FONT></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT COLOR="#000000"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><SPAN LANG="da-DK"><B>$SAT,1557,432000.000,19,2,229.8,39.0,-0.0806,-0.0003,1,28,1,1,1,0,1,0</B></SPAN></FONT></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT COLOR="#000000"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><SPAN LANG="da-DK"><B>$SAT,1557,432000.000,21,1,61.1,28.1,-1.0704,0.0001,1,41,1,1,1,0,1,0</B></SPAN></FONT></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT COLOR="#000000"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><SPAN LANG="da-DK"><B>$SAT,1557,432000.000,21,2,61.1,28.1,1.0139,0.0001,1,19,1,1,1,0,1,0</B></SPAN></FONT></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT COLOR="#000000"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><SPAN LANG="da-DK"><B>$SAT,1557,432000.000,23,1,257.9,29.9,-1.3258,-0.0000,1,45,1,1,1,0,1,0</B></SPAN></FONT></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT COLOR="#000000"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><SPAN LANG="da-DK"><B>$SAT,1557,432000.000,23,2,257.9,29.9,0.4155,0.0000,1,23,1,1,1,0,1,0</B></SPAN></FONT></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT COLOR="#000000"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><SPAN LANG="da-DK"><B>$SAT,1557,432000.000,25,1,317.0,24.7,0.8868,0.0002,1,41,1,1,1,0,1,0</B></SPAN></FONT></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT COLOR="#000000"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><SPAN LANG="da-DK"><B>$SAT,1557,432000.000,25,2,317.0,24.7,0.1811,0.0003,1,19,1,1,1,0,1,0</B></SPAN></FONT></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT COLOR="#000000"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><SPAN LANG="da-DK"><B>$SAT,1557,432000.000,31,1,145.1,32.5,0.6140,-0.0001,1,44,1,1,1,0,1,0</B></SPAN></FONT></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT COLOR="#000000"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><SPAN LANG="da-DK"><B>$SAT,1557,432000.000,31,2,145.1,32.5,-0.2397,-0.0001,1,26,1,1,1,0,1,0</B></SPAN></FONT></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT COLOR="#000000"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><SPAN LANG="da-DK"><B>$SAT,1557,432000.000,R9,1,105.7,78.1,-0.1172,-0.0001,1,45,1,1,1,0,1,0</B></SPAN></FONT></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT COLOR="#000000"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><SPAN LANG="da-DK"><B>$SAT,1557,432000.000,R9,2,105.7,78.1,0.0000,0.0000,0,0,0,0,0,1,0,0</B></SPAN></FONT></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT COLOR="#000000"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><SPAN LANG="da-DK"><B>$SAT,1557,432000.000,R10,1,331.5,41.7,-0.1425,0.0002,1,43,1,1,1,0,1,0</B></SPAN></FONT></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT COLOR="#000000"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><SPAN LANG="da-DK"><B>$SAT,1557,432000.000,R10,2,331.5,41.7,0.0349,0.0001,1,30,1,1,1,0,1,0</B></SPAN></FONT></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT COLOR="#000000"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><SPAN LANG="da-DK"><B>$SAT,1557,432000.000,R19,1,18.6,61.2,-0.7708,-0.0000,1,46,1,1,1,0,1,0</B></SPAN></FONT></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT COLOR="#000000"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><SPAN LANG="da-DK"><B>$SAT,1557,432000.000,R19,2,18.6,61.2,0.1898,-0.0001,1,39,1,0,1,0,0,0</B></SPAN></FONT></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT COLOR="#000000"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>$SAT,1557,432000.000,R20,1,235.7,55.6,1.0305,-0.0000,1,42,1,1,1,0,1,0</B></FONT></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT COLOR="#000000"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>$SAT,1557,432000.000,R20,2,235.7,55.6,-0.2247,-0.0001,1,39,1,1,1,0,1,0</B></FONT></FONT></FONT></P>
<H2 CLASS="western" STYLE="page-break-before: always"><A NAME="__RefHeading__24427_755379278"></A><A NAME="_Toc352540077"></A>
B.4	Configuration File</H2>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=2><B>DESCRIPTION</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in">A configuration file
containing processing options, solution options and file options for
RTKNAVI, RTKPOST, RTKRCV and RNX2RTKP. That is a text file which
contains the <FONT FACE="Courier New, serif"><B>Keyword = Value</B></FONT>
form records indicating the various options. For enumeration values,
the selectable value is either of a number (0,1,2,...) or an
enumeration label (off, on, ...). The line starting with <FONT FACE="Courier New, serif"><B>#</B></FONT>
and the texts after <FONT FACE="Courier New, serif"><B>#</B></FONT>
in a line are treated as comments. For the contents of the
configuration file, refer 3.5 Configure Positioning Options for
RTKNAVI and RTKPOST.</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=2><B>EXAMPLE</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>#
RTKNAVI options (2013/03/01 10:41:04, v.2.4.2)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>pos1-posmode
      =single     #
(0:single,1:dgps,2:kinematic,3:static,4:movingbase,5:fixed,6:ppp-kine,7:ppp-static)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>pos1-frequency
    =l1+l2      # (1:l1,2:l1+l2,3:l1+l2+l5)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>pos1-soltype
      =forward    # (0:forward,1:backward,2:combined)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>pos1-elmask
       =10         # (deg)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>pos1-snrmask_r
    =off        # (0:off,1:on)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>pos1-snrmask_b
    =off        # (0:off,1:on)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>pos1-snrmask_L1
   =0,0,0,0,0,0,0,0,0</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>pos1-snrmask_L2
   =0,0,0,0,0,0,0,0,0</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>pos1-snrmask_L5
   =0,0,0,0,0,0,0,0,0</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>pos1-dynamics
     =off        # (0:off,1:on)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>pos1-tidecorr
     =off        # (0:off,1:on)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>pos1-ionoopt
      =brdc       #
(0:off,1:brdc,2:sbas,3:dual-freq,4:est-stec,5:ionex-tec,6:qzs-brdc,7:qzs-lex,8:vtec_sf,9:vtec_ef,10:gtec)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>pos1-tropopt
      =saas       # (0:off,1:saas,2:sbas,3:est-ztd,4:est-ztdgrad)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>pos1-sateph
       =brdc       #
(0:brdc,1:precise,2:brdc+sbas,3:brdc+ssrapc,4:brdc+ssrcom)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>pos1-posopt1
      =on         # (0:off,1:on)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>pos1-posopt2
      =on         # (0:off,1:on)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>pos1-posopt3
      =on         # (0:off,1:on)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>pos1-posopt4
      =on         # (0:off,1:on)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>pos1-posopt5
      =off        # (0:off,1:on)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>pos1-exclsats
     =           # (prn ...)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>pos1-navsys
       =63         # (1:gps+2:sbas+4:glo+8:gal+16:qzs+32:comp)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>pos2-armode
       =fix-and-hold #
(0:off,1:continuous,2:instantaneous,3:fix-and-hold)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>pos2-gloarmode
    =off        # (0:off,1:on,2:autocal)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>pos2-arthres
      =3</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>pos2-arlockcnt
    =0</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>pos2-arelmask
     =20         # (deg)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>pos2-arminfix
     =0</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>pos2-elmaskhold
   =0          # (deg)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>pos2-aroutcnt
     =5</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>pos2-maxage
       =30         # (s)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>pos2-slipthres
    =0.05       # (m)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>pos2-rejionno
     =30         # (m)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>pos2-rejgdop
      =30</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>pos2-niter
        =1</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>pos2-baselen
      =0          # (m)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>pos2-basesig
      =0          # (m)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>out-solformat
     =llh        # (0:llh,1:xyz,2:enu,3:nmea)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>out-outhead
       =off        # (0:off,1:on)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>out-outopt
        =off        # (0:off,1:on)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>out-timesys
       =gpst       # (0:gpst,1:utc,2:jst)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>out-timeform
      =hms        # (0:tow,1:hms)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>out-timendec
      =3</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>out-degform
       =deg        # (0:deg,1:dms)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>out-fieldsep
      =</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>out-height
        =geodetic   # (0:ellipsoidal,1:geodetic)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>out-geoid
         =internal   #
(0:internal,1:egm96,2:egm08_2.5,3:egm08_1,4:gsi2000)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>out-solstatic
     =all        # (0:all,1:single)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>out-nmeaintv1
     =1          # (s)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>out-nmeaintv2
     =1          # (s)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>out-outstat
       =off        # (0:off,1:state,2:residual)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>stats-eratio1
     =300</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>stats-eratio2
     =300</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>stats-errphase
    =0.003      # (m)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>stats-errphaseel
  =0.003      # (m)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>stats-errphasebl
  =0          # (m/10km)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>stats-errdoppler
  =1          # (Hz)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>stats-stdbias
     =30         # (m)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>stats-stdiono
     =0.03       # (m)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>stats-stdtrop
     =0.3        # (m)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>stats-prnaccelh
   =10         # (m/s^2)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>stats-prnaccelv
   =10         # (m/s^2)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>stats-prnbias
     =0.0001     # (m)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>stats-prniono
     =0.001      # (m)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>stats-prntrop
     =0.0001     # (m)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>stats-clkstab
     =5e-12      # (s/s)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>ant1-postype
      =llh        #
(0:llh,1:xyz,2:single,3:posfile,4:rinexhead,5:rtcm)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>ant1-pos1
         =90         # (deg|m)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>ant1-pos2
         =0          # (deg|m)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>ant1-pos3
         =-6335367.6285 # (m|m)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>ant1-anttype
      =NOV702GG</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>ant1-antdele
      =0          # (m)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>ant1-antdeln
      =0          # (m)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>ant1-antdelu
      =0          # (m)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>ant2-postype
      =rtcm       #
(0:llh,1:xyz,2:single,3:posfile,4:rinexhead,5:rtcm)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>ant2-pos1
         =0          # (deg|m)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>ant2-pos2
         =0          # (deg|m)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>ant2-pos3
         =0          # (m|m)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>ant2-anttype
      =TRM29659.00</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>ant2-antdele
      =0          # (m)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>ant2-antdeln
      =0          # (m)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>ant2-antdelu
      =0          # (m)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>misc-timeinterp
   =off        # (0:off,1:on)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>misc-sbasatsel
    =0          # (0:all)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>misc-rnxopt1
      =</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>misc-rnxopt2
      =</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>file-satantfile
   =Y:\madoca\data\igs08.atx</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>file-rcvantfile
   =Y:\madoca\data\igs08.atx</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>file-staposfile
   =</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>file-geoidfile
    =</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>file-ionofile
     =</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>file-dcbfile
      =Y:\madoca\data\dcb\P1P21201.DCB</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>file-eopfile
      =</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>file-blqfile
      =</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>file-tempdir
      =C:\Temp</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>file-geexefile
    =</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>file-solstatfile
  =</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>file-tracefile
    =</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>inpstr1-type
      =ntripcli   #
(0:off,1:serial,2:file,3:tcpsvr,4:tcpcli,7:ntripcli,8:ftp,9:http)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>inpstr2-type
      =off        #
(0:off,1:serial,2:file,3:tcpsvr,4:tcpcli,7:ntripcli,8:ftp,9:http)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>inpstr3-type
      =off        #
(0:off,1:serial,2:file,3:tcpsvr,4:tcpcli,7:ntripcli,8:ftp,9:http)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>inpstr1-path
      =kaiyodai:tuomsat00@mgex.igs-ip.net:2101/CUT07:</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>inpstr2-path
      =</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>inpstr3-path
      =</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>inpstr1-format
    =rtcm3      #
(0:rtcm2,1:rtcm3,2:oem4,3:oem3,4:ubx,5:ss2,6:hemis,7:skytraq,8:gw10,9:javad,15:sp3)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>inpstr2-format
    =rtcm3      #
(0:rtcm2,1:rtcm3,2:oem4,3:oem3,4:ubx,5:ss2,6:hemis,7:skytraq,8:gw10,9:javad,15:sp3)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>inpstr3-format
    =rtcm3      #
(0:rtcm2,1:rtcm3,2:oem4,3:oem3,4:ubx,5:ss2,6:hemis,7:skytraq,8:gw10,9:javad,15:sp3)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>inpstr2-nmeareq
   =off        # (0:off,1:latlon,2:single)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>inpstr2-nmealat
   =26.37293571 # (deg)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>inpstr2-nmealon
   =127.143649075 # (deg)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>outstr1-type
      =off        #
(0:off,1:serial,2:file,3:tcpsvr,4:tcpcli,6:ntripsvr)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>outstr2-type
      =off        #
(0:off,1:serial,2:file,3:tcpsvr,4:tcpcli,6:ntripsvr)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>outstr1-path
      =</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>outstr2-path
      =</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>outstr1-format
    =llh        # (0:llh,1:xyz,2:enu,3:nmea)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>outstr2-format
    =nmea       # (0:llh,1:xyz,2:enu,3:nmea)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>logstr1-type
      =off        #
(0:off,1:serial,2:file,3:tcpsvr,4:tcpcli,6:ntripsvr)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>logstr2-type
      =off        #
(0:off,1:serial,2:file,3:tcpsvr,4:tcpcli,6:ntripsvr)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>logstr3-type
      =off        #
(0:off,1:serial,2:file,3:tcpsvr,4:tcpcli,6:ntripsvr)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>logstr1-path
      =</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>logstr2-path
      =</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>logstr3-path
      =</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>misc-svrcycle
     =10         # (ms)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>misc-timeout
      =30000      # (ms)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>misc-reconnect
    =10000      # (ms)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>misc-nmeacycle
    =5000       # (ms)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>misc-buffsize
     =32768      # (bytes)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>misc-navmsgsel
    =all        # (0:all,1:rover,2:base,3:corr)</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>misc-proxyaddr
    =</B></FONT></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>misc-fswapmargin
  =30         # (s)</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
<BR>
</P>
<H2 CLASS="western" STYLE="page-break-before: always"><A NAME="__RefHeading__24429_755379278"></A><A NAME="_Toc352540078"></A>
B.5	URL List File for GNSS Data</H2>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=2><B>DESCRIPTION</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in">A file containing URL
list of GNSS data in Internet resources. The file is used by RTKGET
to download GNSS data. A line indicates a record of URL for a GNSS
data type. The strings after <FONT FACE="Courier New, serif"><B>#</B></FONT>
are treated as comments. The following table shows the format of the
URL list file for GNSS data.</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<TABLE WIDTH=581 BORDER=1 BORDERCOLOR="#00000a" CELLPADDING=7 CELLSPACING=1 FRAME=HSIDES RULES=ROWS>
	<COL WIDTH=19>
	<COL WIDTH=80>
	<COL WIDTH=359>
	<COL WIDTH=63>
	<THEAD>
		<TR>
			<TD WIDTH=19 HEIGHT=12>
				<P CLASS="western" ALIGN=CENTER>No</P>
			</TD>
			<TD WIDTH=80>
				<P CLASS="western" ALIGN=CENTER>Record/Field</P>
			</TD>
			<TD WIDTH=359>
				<P CLASS="western" ALIGN=CENTER>Description</P>
			</TD>
			<TD WIDTH=63>
				<P CLASS="western" ALIGN=CENTER>Notes</P>
			</TD>
		</TR>
	</THEAD>
	<TBODY>
		<TR VALIGN=TOP>
			<TD WIDTH=19>
				<P CLASS="western">1</P>
			</TD>
			<TD WIDTH=80>
				<P CLASS="western">URL</P>
			</TD>
			<TD WIDTH=359>
				<P CLASS="western" STYLE="margin-bottom: 0in">A line contains a
				URL for a GNSS data type, which consists of the</P>
				<P CLASS="western">following fields separated by spaces.</P>
			</TD>
			<TD WIDTH=63>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=19>
				<P CLASS="western">(1)</P>
			</TD>
			<TD WIDTH=80>
				<P CLASS="western">Data type</P>
			</TD>
			<TD WIDTH=359>
				<P CLASS="western" STYLE="margin-bottom: 0in">GNSS data type ID.
				The ID does not contain spaces. Under-bar &quot;<FONT FACE="Courier New, serif"><B>_</B></FONT>&quot;
				in the data type ID means the separator of each data type
				category.</P>
				<P CLASS="western"><BR>
				</P>
			</TD>
			<TD WIDTH=63>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=19>
				<P CLASS="western">(2)</P>
			</TD>
			<TD WIDTH=80>
				<P CLASS="western">URL address</P>
			</TD>
			<TD WIDTH=359>
				<P CLASS="western" STYLE="margin-bottom: 0in">URL address of the
				GNSS data type. The URL address shall be:</P>
				<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
				</P>
				<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>ftp://&lt;host
				address&gt;/&lt;file path&gt; </B></FONT>or</P>
				<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
				</P>
				<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>http://&lt;host
				address&gt;/&lt;file path&gt;</B></FONT></P>
				<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
				</P>
				<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>ftp,
				http     </B></FONT>: used download protocol</P>
				<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>&lt;host
				address&gt;</B></FONT>: address of the host</P>
				<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><B>&lt;file
				path&gt;   </B></FONT>: download file path in the host. the file
				path can contain the following keywords replaced by date, time,
				station name and environment variable.</P>
				<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
				</P>
				<P CLASS="western" STYLE="margin-bottom: 0in">    <FONT FACE="Courier New, serif"><B>%Y
				-&gt; yyyy    : year (4 digits) (2000-2099)</B></FONT></P>
				<P CLASS="western" STYLE="margin-bottom: 0in">    <FONT FACE="Courier New, serif"><B>%y
				-&gt; yy      : year (2 digits) (00-99)</B></FONT></P>
				<P CLASS="western" STYLE="margin-bottom: 0in">    <FONT FACE="Courier New, serif"><B>%m
				-&gt; mm      : month           (01-12)</B></FONT></P>
				<P CLASS="western" STYLE="margin-bottom: 0in">    <FONT FACE="Courier New, serif"><B>%d
				-&gt; dd      : day of month    (01-31)</B></FONT></P>
				<P CLASS="western" STYLE="margin-bottom: 0in">    <FONT FACE="Courier New, serif"><B>%h
				-&gt; hh      : hours           (00-23)</B></FONT></P>
				<P CLASS="western" STYLE="margin-bottom: 0in">    <FONT FACE="Courier New, serif"><B>%H
				-&gt; a       : hour code       (a-x)</B></FONT></P>
				<P CLASS="western" STYLE="margin-bottom: 0in">    <FONT FACE="Courier New, serif"><B>%M
				-&gt; mm      : minutes         (00-59)</B></FONT></P>
				<P CLASS="western" STYLE="margin-bottom: 0in">    <FONT FACE="Courier New, serif"><B>%n
				-&gt; ddd     : day of year     (001-366)</B></FONT></P>
				<P CLASS="western" STYLE="margin-bottom: 0in">    <FONT FACE="Courier New, serif"><B>%W
				-&gt; wwww    : gps week        (0001-9999)</B></FONT></P>
				<P CLASS="western" STYLE="margin-bottom: 0in">    <FONT FACE="Courier New, serif"><B>%D
				-&gt; d       : day of gps week (0-6)</B></FONT></P>
				<P CLASS="western" STYLE="margin-bottom: 0in">    <FONT FACE="Courier New, serif"><B>%N
				-&gt; d       : sequence number (0- )</B></FONT></P>
				<P CLASS="western" STYLE="margin-bottom: 0in">    <FONT FACE="Courier New, serif"><B>%s
				-&gt; ssss    : station name    (lower-case)</B></FONT></P>
				<P CLASS="western" STYLE="margin-bottom: 0in">    <FONT FACE="Courier New, serif"><B>%S
				-&gt; SSSS    : station name    (upper-case)</B></FONT></P>
				<P CLASS="western" STYLE="margin-bottom: 0in">    <FONT FACE="Courier New, serif"><B>%r
				-&gt; rrrr    : station name</B></FONT></P>
				<P CLASS="western" STYLE="margin-bottom: 0in">    <FONT FACE="Courier New, serif"><B>%{env}
				-&gt; env : environment variable</B></FONT></P>
				<P CLASS="western"><BR>
				</P>
			</TD>
			<TD WIDTH=63>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR VALIGN=TOP>
			<TD WIDTH=19>
				<P CLASS="western">(3)</P>
			</TD>
			<TD WIDTH=80>
				<P CLASS="western" STYLE="margin-bottom: 0in">Default local</P>
				<P CLASS="western">directory</P>
			</TD>
			<TD WIDTH=359>
				<P CLASS="western" STYLE="margin-bottom: 0in">If the local
				directory is not specified in RTKGET, the downloaded files are
				saved in the directory. The directory path can contain keyword as
				same as URL address.</P>
				<P CLASS="western"><BR>
				</P>
			</TD>
			<TD WIDTH=63>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
	</TBODY>
</TABLE>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=2><B>EXAMPLE</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>#--------------------------------------------------------------------------------------</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>#
data type url Address                                              
default local dir</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>#--------------------------------------------------------------------------------------</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>#!
PRODUCT (CDDIS)</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>IGS_EPH
ftp://cddis.gsfc.nasa.gov/gps/products/%W/igs%W%D.sp3.Z         
c:\product\%W</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>IGS_EPH_GLO
ftp://cddis.gsfc.nasa.gov/gps/products/%W/igl%W%D.sp3.Z     
c:\product\%W</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>IGS_CLK
ftp://cddis.gsfc.nasa.gov/gps/products/%W/igs%W%D.clk.Z         
c:\product\%W</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>IGS_CLK_30S
ftp://cddis.gsfc.nasa.gov/gps/products/%W/igs%W%D.clk_30s.Z 
c:\product\%W</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>IGS_ERP
ftp://cddis.gsfc.nasa.gov/gps/products/%W/igs%W7.erp.Z          
c:\product\%W</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>IGR_EPH
ftp://cddis.gsfc.nasa.gov/gps/products/%W/igr%W%D.sp3.Z         
c:\product\%W</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>IGR_CLK
ftp://cddis.gsfc.nasa.gov/gps/products/%W/igr%W%D.clk.Z         
c:\product\%W</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>IGR_ERP
ftp://cddis.gsfc.nasa.gov/gps/products/%W/igr%W%D.erp.Z         
c:\product\%W</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>IGU_EPH
ftp://cddis.gsfc.nasa.gov/gps/products/%W/igu%W%D_%h.sp3.Z      
c:\product\%W</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>IGU_ERP
ftp://cddis.gsfc.nasa.gov/gps/products/%W/igu%W%D_%h.erp.Z      
c:\product\%W</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>IGS_POS
ftp://cddis.gsfc.nasa.gov/gps/products/%W/igs%yP%W.snx.Z        
c:\product\%W</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>IGS_TEC
ftp://cddis.gsfc.nasa.gov/gps/products/ionex/%Y/%n/igsg%n0.%yi.Z
c:\product\%W</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>IGR_TEC
ftp://cddis.gsfc.nasa.gov/gps/products/ionex/%Y/%n/igrg%n0.%yi.Z
c:\product\%W</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT FACE="Courier New, serif"><FONT SIZE=1 STYLE="font-size: 8pt"><B>...</B></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<H1 CLASS="western" STYLE="page-break-before: always"><A NAME="__RefHeading__24431_755379278"></A><A NAME="_Toc352540079"></A>
Appendix C	API References</H1>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in">The following table
shows the list of RTKLIB library functions. For detailed API (calling
convention, description of the function, input and output parameters
and types, return value and type) for a library function, refer the
header comment of each function in the source program in <FONT FACE="Courier New, serif"><B>&lt;install
dir&gt;\rtklib_&lt;ver&gt;\src</B></FONT>. The definition of data
types regarding to the APIs, refer the header file <FONT FACE="Courier New, serif"><B>rtklib.h</B></FONT>
in <FONT FACE="Courier New, serif"><B>&lt;install
dir&gt;\rtklib_&lt;ver&gt;\src</B></FONT>.</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in">The detailed
specifications and some examples of API usages will be also provided
as RTKLIB API Reference Manual.</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" ALIGN=CENTER STYLE="margin-bottom: 0in">Table C-1 
 RTKLIB API function List ( <FONT FACE="Courier New, serif"><B>*</B></FONT>:
added in ver. 2.4.2,<FONT FACE="Courier New, serif"><B> **</B></FONT>:
modified in ver. 2.4.2)</P>
<TABLE WIDTH=567 BORDER=1 BORDERCOLOR="#00000a" CELLPADDING=7 CELLSPACING=1 FRAME=HSIDES RULES=ROWS>
	<COL WIDTH=117>
	<COL WIDTH=301>
	<COL WIDTH=103>
	<THEAD>
		<TR>
			<TD WIDTH=117 HEIGHT=8>
				<P CLASS="western" ALIGN=CENTER>Function</P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western" ALIGN=CENTER>Description</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western" ALIGN=CENTER>Source Program</P>
			</TD>
		</TR>
	</THEAD>
	<TBODY>
		<TR>
			<TD WIDTH=117 HEIGHT=11>
				<P CLASS="western"><BR>
				</P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western" ALIGN=CENTER>Satellite number/system functions</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>satno()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Satellite system and PRN/slot number to
				satellite number</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>satsys()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Satellite number to satellite system</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>satid2no()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Satellite ID to satellite number</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>satno2id()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Satellite number to satellite ID 
				</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>obs2code()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Observation type string to observation code 
				</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c **</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>code2obs()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Observation code to observation code string  
				</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c **</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>satexclude()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Test excluded satellites</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c *</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>testsnr()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Test SNR mask</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c *</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>setcodepri()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Set code priority for multiple codes</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c *</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>getcodepri()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Get code priority for multiple codes</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c *</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117 HEIGHT=11>
				<P CLASS="western"><BR>
				</P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western" ALIGN=CENTER>Matrix and vector functions</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>mat()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">New matrix</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>imat()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">New integer matrix</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>zeros()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">New zero matrix</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>eye()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">New identity matrix</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>dot()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Inner Product</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>norm()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Euclid norm</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>cross3()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Outer product of 3D vectors</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>normv3()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Normalize 3D vector</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>matcpy()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Copy matrix</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>matmul()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Multiply matrix</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>matinv()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Inverse of matrix</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>solve()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Solve linear equation</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>lsq()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Least square estimation</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>filter()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Kalman filter state update</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117 HEIGHT=1>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>smoother()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Kalman smoother 
				</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117 HEIGHT=1>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>matprint()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Print matrix</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117 HEIGHT=1>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>matfprint()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Print matrix to file</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117 HEIGHT=13>
				<P CLASS="western"><BR>
				</P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western" ALIGN=CENTER>Time and string functions</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>str2num()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">String to number</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>str2time()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">String to time</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>time2str()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Time to string</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>epoch2time()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Calendar day/time to time</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>time2epoch()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Time to calendar day/time</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>gpst2time()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">GPS week/TOW to time</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>time2gpst()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Time to GPS week/TOW</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>gst2time()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">GST week/TOW to time</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>time2gst()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Time to GST week/TOW</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>bdt2time()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">BDT week/TOW to time</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c *</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>time2bdt()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Time to BDT week/TOW</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c *</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>time_str()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Get Time String</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>timeadd()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Add time</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>timediff()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Time difference</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>gpst2utc()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">GPS Time to UTC</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>utc2gpst()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">UTC to GPS Time</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>gpst2bdt()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">GPS Time to BDT</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c *</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>bdt2gpst()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">BDT to GPS Time</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c *</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>timeget()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Get current time in UTC</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>timeset()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Set current time in UTC</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>time2doy()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Time to Day of Year</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>utc2gmst()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">UTC to Greenwich Mean Sidereal Time</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c *</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>adjgpsweek()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Adjust GPS week number</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>tickget()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Get current tick time</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>sleepms()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Sleep for milliseconds</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>reppath()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Replace file path</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>reppaths()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Replace file paths</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117 HEIGHT=14>
				<P CLASS="western"><BR>
				</P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western" ALIGN=CENTER>Coordinates functions</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>ecef2pos()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">ECEF to geodetic position</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>pos2ecef()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Geodetic to ECEF position</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>ecef2enu()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">ECEF to local coordinates</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>enu2ecef()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Local to ECEF coordinates</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>covenu()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Covariance in local coordinates</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>covecef()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Covariance in ECEF coordinates</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>xyz2enu()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">ECEF to ENU local coordinate transformation
				matrix</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>eci2ecef()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">ECI to ECEF transformation matrix</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c **</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>deg2dms()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Convert degree to deg-min-sec</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>dms2deg()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Convert deg-min-sec to degree</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117 HEIGHT=15>
				<P CLASS="western"><BR>
				</P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western" ALIGN=CENTER>Input/output functions</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>readpos()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Read station positions</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>sortobs()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Sort observation data</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>uniqnav()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Delete duplicated ephemerides in navigation
				data</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>screent()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Screen data by time and interval</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>readnav()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Read navigation data from file</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>savenav()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Save navigation data to file</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>freeobs()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Free memory for observation data</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>freenav()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Free memory for navigation data</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117 HEIGHT=15>
				<P CLASS="western"><BR>
				</P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western" ALIGN=CENTER>Debug trace functions</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>traceopen()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Open trace file</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>traceclose()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Close trace file</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>trace()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Output trace</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>tracet()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Output trace with time tag</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>tracemat()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Output trace as matrix printing</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>traceobs()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Output trace as observation data printing</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>traceonav()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Output trace as GPS navigation messages</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>tracegnav()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Output trace as GLONASS navigation messages</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>tracehnav()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Output trace as GEO navigation messages</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>tracepeph()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Output trace as precise ephemeris</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>tracepclk()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Output trace as precise clock</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>traceb()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Output trace as binary dump</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117 HEIGHT=15>
				<P CLASS="western"><BR>
				</P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western" ALIGN=CENTER>Platform dependent functions</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>execcmd()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Execute command</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>expath()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Expand file path</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>createdir()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Create directory</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117 HEIGHT=12>
				<P CLASS="western"><BR>
				</P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western" ALIGN=CENTER>Positioning models</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>satwavelen()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Satellite signal carrier wave length</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>satazel()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Satellite azimuth/elevation angle</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>geodist()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Geometric distance</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>dops()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Compute DOPs</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>csmooth()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Carrier smoothing</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117 HEIGHT=10>
				<P CLASS="western"><BR>
				</P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western" ALIGN=CENTER>Atmosphere models</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>ionmodel()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Ionospheric model</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>ionmapf()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Ionospheric mapping function</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>ionppp()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Ionospheric pierce point position</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>tropmodel()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Tropospheric model</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>tropmapf()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Tropospheric mapping function</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>iontec()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Ionosphere model by TEC grid data</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>ionex.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>readtec()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Read IONEX TEC grid file</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>ionex.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>ionocorr()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Ionosphere correction</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>pntpos.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>tropcorr()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Troposphere correction</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>pntpos.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117 HEIGHT=10>
				<P CLASS="western"><BR>
				</P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western" ALIGN=CENTER>Antenna models</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>readpcv()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Read antenna parameters</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>searchpcv()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Search antenna parameters</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>antmodel()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Receiver antenna model</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c **</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>antmodel_s()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Satellite antenna model</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117 HEIGHT=10>
				<P CLASS="western"><BR>
				</P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western" ALIGN=CENTER>Earth tides models</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>sunmoonpos()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Sun and moon position</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c **</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>tidedisp()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Displacements by earth tides</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>ppp.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117 HEIGHT=14>
				<P CLASS="western"><BR>
				</P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western" ALIGN=CENTER>Geoid model</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>opengeoid()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Open external geoid file</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>geoid.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>closegeoid()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Close external geoid file</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>geoid.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>geoidh()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Geoid height</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>geoid.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117 HEIGHT=14>
				<P CLASS="western"><BR>
				</P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western" ALIGN=CENTER>Datum transformation</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>loaddatump()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Load datum transformation parameter</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>datum.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>tokyo2jgd()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Tokyo datum to JGD2000 datum</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>datum.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>jgd2tokyo()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">JGD2000 datum to Tokyo datum</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>datum.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117 HEIGHT=15>
				<P CLASS="western"><BR>
				</P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western" ALIGN=CENTER>RINEX functions</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>readrnx()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Read RINEX file</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rinex.c **</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>readrnxt()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Read RINEX file in time range/interval</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rinex.c **</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>readrnxc()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Read RINEX clock file</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rinex.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>outrnxobsh()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Output RINEX OBS header</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rinex.c **</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>outrnxobsb()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Output RINEX OBS body</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rinex.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>outrnxnavh()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Output RINEX NAV header</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rinex.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>outrnxgnavh()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Output RINEX GLONASS NAV header</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rinex.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>outrnxhnavh()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Output RINEX GEO NAV header</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rinex.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>outrnxlnavh()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Output RINEX Galileo NAV header</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rinex.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>outrnxqnavh()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Output RINEX QZSS NAV header</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rinex.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>outrnxcnavh()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Output RINEX BeiDou NAV header</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rinex.c *</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>outrnxnavb()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Output RINEX NAV body</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rinex.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>outrnxgnavb()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Output RINEX GLONASS NAV body</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rinex.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>outrnxhnavb()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Output RINEX GEO NAV body</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rinex.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>uncompress()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Uncompress file</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rinex.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>init_rnxctr()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Initialize RINEX control</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rinex.c *</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>free_rnxctr()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Free RINEX control</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rinex.c *</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>open_rnxctr()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Open RINEX control</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rinex.c *</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>input_rnxctr()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Input next RINEX data by RINEX control</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rinex.c *</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>convrnx()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">RINEX converter</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>convrnx.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117 HEIGHT=15>
				<P CLASS="western"><BR>
				</P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western" ALIGN=CENTER>Ephemeris functions</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>eph2clk()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Broadcast ephemeris to satellite clock-bias</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>ephemeris.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>geph2clk()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">GLONASS ephemeris to satellite clock-bias</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>ephemeris.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>seph2clk()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">GEO ephemeris to satellite clock-bias</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>ephemeris.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>eph2pos()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Broadcast ephemeris to satellite
				position/clock-bias</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>ephemeris.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>geph2pos()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">GLONASS ephemeris to satellite
				position/clock-bias</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>ephemeris.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>seph2pos()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">GEO ephemeris to satellite position/clock-bias</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>ephemeris.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>peph2pos()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Precise ephemeris to satellite
				position/clock-bias</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>preceph.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>satantoff()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Satellite antenna phase center offset</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>ephemeris.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>satpos()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Satellite position/clock-bias</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>ephemeris.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>satposs()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Satellite positions/clock-biases</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>ephemeris.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>readsp3()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Read SP3 file</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>preceph.c
				**</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>readsap()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Read satellite antenna phase center parameters</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>preceph.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>readdcb()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Read DCB parameters</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>preceph.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>alm2pos()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Almanac to satellite position/clock-bias</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>preceph.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>tle_read()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Read TLE data file</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>tle.c *</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>tle_name_read()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Read TLE satellite name file</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>tle.c *</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>tle_pos()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Satellite position and velocity with TLE data</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>tle.c *</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117 HEIGHT=14>
				<P CLASS="western"><BR>
				</P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western" ALIGN=CENTER>Receiver raw data functions</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>getbitu()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Extract unsigned bits 
				</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>getbits()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Extract signed bits 
				</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>setbitu()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Set unsigned bits 
				</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c *</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>setbits()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Set signed bits 
				</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c *</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>crc32()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">CRC32 parity</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>crc24q()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">CRC24Q parity</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>crc16()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">CRC16 parity</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c *</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>decode_word()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Decode navigation data word 
				</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rcvraw.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>decode_frame()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Decode navigation data frame 
				</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rcvraw.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>init_raw()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Initialize receiver raw data control 
				</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rcvraw.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>free_raw()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Free receiver raw data control 
				</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rcvraw.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>input_raw()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Input receiver raw data from stream 
				</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rcvraw.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>input_rawf()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Input receiver raw data from file 
				</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rcvraw.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117 HEIGHT=15>
				<P CLASS="western"><BR>
				</P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western" ALIGN=CENTER>Receiver dependent functions</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>input_oem4()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Input OEM4/V raw data from stream 
				</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rcv/novatel.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>input_oem3()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Input OEM3 raw data from stream</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rcv/novatel.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>input_ubx()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Input u-blox raw data from stream</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rcv/ublox.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>input_ss2()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Input Superstar II raw data from stream</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rcv/ss2.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>input_cres()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Input Crescent raw data from stream</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rcv/crescent.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>input_stq()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Input SkyTraq raw data from stream</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rcv/skytraq.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>input_gw10()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Input Furuno GW-10-II/III raw data from stream</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rcv/gw10.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>input_javad()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Input JAVAD GRIL/GREIS raw data from stream</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rcv/javad.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>input_nvs()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Input NVS BINR raw data from stream</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rcv/nvs.c *</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>input_binex()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Input BINEX data from stream</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rcv/binex.c
				*</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>input_oem3f()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Input OEM3 raw data from file</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rcv/novatel.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>input_oem4f()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Input OEM4/V raw data from file</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rcv/novatel.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>input_ubxf()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Input u-blox raw data from file</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rcv/ublox.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>input_ss2f()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Input Superstar II raw data from file</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rcv/ss2.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>input_cresf()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Input Crescent raw data from file</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rcv/crescent.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>input_stqf()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Input SkyTraq raw data from file</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rcv/skytraq.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>input_gw10f()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Input Furuno GW-10-II/III raw data from file</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rcv/gw10.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>input_javadf()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Input JAVAD GRIL/GREIS raw data from file</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rcv/javad.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>input_nvsf()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Input NVS BINR raw data from file</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rcv/nvs.c *</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>input_binexf()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Input BINEX data from file</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rcv/binex.c
				*</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>gen_ubx()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Generate u-blox binary command</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rcv/ublox.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>gen_stq()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Generate SkyTraq binary command</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rcv/skytraq.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>gen_nvs()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Generate NVS BINR binary command</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rcv/nvs.c *</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117 HEIGHT=15>
				<P CLASS="western"><BR>
				</P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western" ALIGN=CENTER>RTCM functions</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>init_rtcm()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Initialize RTCM control</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtcm.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>free_rtcm()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Free RTCM control</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtcm.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>input_rtcm2()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Input RTCM 2 message from stream 
				</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtcm.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>input_rtcm3()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Input RTCM 3 message from stream 
				</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtcm.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>input_rtcm2f()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Input RTCM 2 message from file 
				</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtcm.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>input_rtcm3f()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Input RTCM 3 message from file 
				</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtcm.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>gen_rtcm2()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Generate RTCM 2 message 
				</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtcm.c *</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>gen_rtcm3()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Generate RTCM 3 message 
				</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtcm.c *</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117 HEIGHT=10>
				<P CLASS="western"><BR>
				</P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western" ALIGN=CENTER>Solution functions</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>initsolbuf()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Initialize solution buffer</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>solution.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>freesolbuf()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Free solution buffer</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>solution.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>freesolstatbuf()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Free solution status buffer</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>solution.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>getsol()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Get solution data from solution buffer</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>solution.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>addsol()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Add solution data to solution buffer</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>solution.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>readsol()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Read solution data  from solutions files</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>solution.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>readsolt()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Read solution data  in time range/interval</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>solution.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>readsolstat()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Read solution status from file</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>solution.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>readsolstatt()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Read solution status in time range/interval</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>solution.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>inputsol()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Input solution data from stream</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>solution.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>outprcopts()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Output processing options to string</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>solution.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>outsolheads()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Output solution header to string</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>solution.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>outsols()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Output solution body to string</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>solution.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>outsolexs()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Output extended solution to string</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>solution.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>outprcopt()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Output processing options to file</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>solution.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>outsolhead()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Output solution header to file</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>solution.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>outsol()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Output solution body to file</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>solution.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>outsolex()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Output extended solution to file</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>solution.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>outnmea_rmc()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Output NMEA GPRMC sentence</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>solution.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>outnmea_gga()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Output NMEA GPGGA sentence</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>solution.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>outnmea_gsa()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Output NMEA GPGSA, GLGSA, GAGSA sentences</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>solution.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>outnmea_gsv()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Output NMEA GPGSV, GLGSV, GAGSV sentences</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>solution.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117 HEIGHT=10>
				<P CLASS="western"><BR>
				</P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western" ALIGN=CENTER>Convert solutions to Google Earth
				KML file</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>convkml()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Convert solutions to Google Earth KML file</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>convkml.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117 HEIGHT=14>
				<P CLASS="western"><BR>
				</P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western" ALIGN=CENTER>SBAS functions</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>sbsreadmsg()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Read SBAS message file</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>sbas.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>sbsreadsmgt()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Read SBAS message file in time range</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>sbas.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>sbsoutmsg()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Output SBAS messages</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>sbas.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>sbsdecodemsg()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Decode SBAS message</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>sbas.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>sbsupdatecorr()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Update SBAS corrections</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>sbas.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>sbssatcorr()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">SBAS satellite correction</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>sbas.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>sbsioncorr()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">SBAS ionospheric correction</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>sbas.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>sbstropcorr()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">SBAS tropospheric correction</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>sbas.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117 HEIGHT=14>
				<P CLASS="western"><BR>
				</P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western" ALIGN=CENTER>Options functions</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>searchopt()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Search option</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>options.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>str2opt()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">String to option value</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>options.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>opt2str()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Option value to string</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>options.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>opt2buf()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Option to string</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>options.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>loadopts()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Load options from file</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>options.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>saveopts()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Save options to file</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>options.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>resetsysopts()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Reset system options to default</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>options.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>getsysopts()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Get system options</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>options.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>setsysopts()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Set system options</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>options.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117 HEIGHT=17>
				<P CLASS="western"><BR>
				</P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western" ALIGN=CENTER>Stream data input/output
				functions</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>strinitcom()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Initialize stream communication environment</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>stream.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>strinit()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Initialize stream</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>stream.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>strlock()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Lock stream</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>stream.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>strunlock()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Unlock stream</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>stream.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>stropen()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Open stream</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>stream.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>strclose()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Close stream</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>stream.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>strread()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Read stream</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>stream.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>strwrite()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Write stream</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>stream.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>strsync()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Time sync stream</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>stream.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>strstat()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Get stream status</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>stream.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>strsum()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Get stream statistics summary</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>stream.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>strsetopt()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Set stream options</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>stream.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>strgettime()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Get current time from stream</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>stream.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>strsendnmea()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Send NMEA message to stream</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>stream.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>strsendcmd()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Send receiver command to stream</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>stream.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>strsettimeout()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Set stream timeout parameters</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>stream.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>strsetdir()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Set local directory</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>stream.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>strsetproxy()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Set proxy address</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>stream.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117 HEIGHT=17>
				<P CLASS="western"><BR>
				</P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western" ALIGN=CENTER>Integer ambiguity resolution</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>lambda()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">LAMBDA/MLAMBDA integer least-square estimation</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>lambda.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117 HEIGHT=10>
				<P CLASS="western"><BR>
				</P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western" ALIGN=CENTER>Standard positioning</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>pntpos()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Standard positioning</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>pntpos.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117 HEIGHT=17>
				<P CLASS="western"><BR>
				</P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western" ALIGN=CENTER>Precise positioning</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkinit()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Initialize RTK control struct</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkpos.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkfree()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Free RTK control struct</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkpos.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkpos()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Precise positioning</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkpos.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkopenstat()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Open solution status file</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkpos.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkclosestat()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Close solution status file</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkpos.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117 HEIGHT=17>
				<P CLASS="western"><BR>
				</P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western" ALIGN=CENTER>Precise point positioning</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>pppos()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Precise point positioning (PPP)</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>ppp.c *</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>pppnx()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Number of estimated states for PPP</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>ppp.c *</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>pppoutsolstat()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Output solution statistics for PPP</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>ppp.c *</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>windupcorr()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Phase windup correction</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtkcmn.c *</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>pppamb()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Resolve integer ambiguity for PPP</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>ppp_ar.c *</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117 HEIGHT=17>
				<P CLASS="western"><BR>
				</P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western" ALIGN=CENTER>Post-processing positioning</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>postpos()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Post-processing positioning</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>postpos.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117 HEIGHT=17>
				<P CLASS="western"><BR>
				</P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western" ALIGN=CENTER>Stream server functions</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>strsvrinit()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Initialize stream server</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>streamsvr.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>strsvrstart()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Start stream server</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>streamsvr.c
				**</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>strsvrstop()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Stop stream server</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>streamsvr.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>strsvrstat()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Get stream server status</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>streamsvr.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>strconvnew()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Generate stream converter 
				</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>streamsvr.c
				*</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>strconvfree()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Free stream converter</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>streamsvr.c
				*</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117 HEIGHT=17>
				<P CLASS="western"><BR>
				</P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western" ALIGN=CENTER>RTK server functions</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtksvrinit()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Initialize RTK server</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtksvr.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtksvrstart()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Start RTK server</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtksvr.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtksvrstop()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Stop RTK server</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtksvr.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtksvropenstr()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Open output/log stream</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtksvr.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtksvrclosestr()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Close output/log stream</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtksvr.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtksvrlock()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Lock RTK server</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtksvr.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtksvrunlock()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Unlock RTK server</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtksvr.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtksvrostat()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Get RTK observation data status</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtksvr.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtksvrsstat()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Get RTK stream status</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>rtksvr.c</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117 HEIGHT=17>
				<P CLASS="western"><BR>
				</P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western" ALIGN=CENTER>Downloader functions</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>dl_readurls()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Read URL address list file of GNSS data</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>download.c
				*</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>dl_readstas()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Read station list file for download</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>download.c
				*</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>dl_exec()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Execute download of GNSS data</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>download.c
				*</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>dl_test()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Execute local file test of GNSS data</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>download.c
				*</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117 HEIGHT=17>
				<P CLASS="western"><BR>
				</P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western" ALIGN=CENTER>QZSS LEX functions</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>lexupdatecorr()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Update LEX corrections</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>qzslex.c *</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>lexreadmsg()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Read LEX message log file</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>qzslex.c *</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>lexoutmsg()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Output LEX message log</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>qzslex.c *</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>lexconvbin()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">Convert LEX binary to LEX message log</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>qzslex.c *</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>lexeph2pos()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">LEX satellite ephemeris and clock correction</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>qzslex.c *</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>lexioncorr()</B></FONT></P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western">LEX ionosphere correction</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><FONT FACE="Courier New, serif"><B>qzslex.c *</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=117>
				<P CLASS="western"><BR>
				</P>
			</TD>
			<TD WIDTH=301>
				<P CLASS="western"><BR>
				</P>
			</TD>
			<TD WIDTH=103>
				<P CLASS="western"><BR>
				</P>
			</TD>
		</TR>
	</TBODY>
</TABLE>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
<BR>
</P>
<H1 CLASS="western" STYLE="page-break-before: always"><A NAME="__RefHeading__24433_755379278"></A><A NAME="_Toc352540080"></A>
Appendix D	Files and Messages</H1>
<H2 CLASS="western"><A NAME="__RefHeading__24435_755379278"></A><A NAME="_Toc352540081"></A>
D.1	Supported RINEX Files</H2>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in">Supported RINEX versions and files by
RTKLIB are shown in the following table. 
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<TABLE WIDTH=585 BORDER=1 BORDERCOLOR="#00000a" CELLPADDING=7 CELLSPACING=1 FRAME=HSIDES RULES=ROWS>
	<COL WIDTH=43>
	<COL WIDTH=16>
	<COL WIDTH=17>
	<COL WIDTH=17>
	<COL WIDTH=17>
	<COL WIDTH=17>
	<COL WIDTH=18>
	<COL WIDTH=16>
	<COL WIDTH=17>
	<COL WIDTH=17>
	<COL WIDTH=17>
	<COL WIDTH=17>
	<COL WIDTH=17>
	<COL WIDTH=33>
	<COL WIDTH=33>
	<COL WIDTH=32>
	<TR>
		<TD ROWSPAN=2 WIDTH=43 HEIGHT=7>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="margin-bottom: 0in; widows: 0; orphans: 0">
			RINEX</P>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Version</P>
		</TD>
		<TD COLSPAN=6 WIDTH=176>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Observation
			Data</P>
		</TD>
		<TD COLSPAN=6 WIDTH=176>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Navigation
			Messages</P>
		</TD>
		<TD WIDTH=33>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Met.</P>
		</TD>
		<TD WIDTH=33>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">CLK</P>
		</TD>
		<TD WIDTH=32>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="margin-bottom: 0in; widows: 0; orphans: 0">
			GEO</P>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">BRDC</P>
		</TD>
	</TR>
	<TR>
		<TD WIDTH=16>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>G</B></FONT></P>
		</TD>
		<TD WIDTH=17>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>R</B></FONT></P>
		</TD>
		<TD WIDTH=17>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>E</B></FONT></P>
		</TD>
		<TD WIDTH=17>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>J</B></FONT></P>
		</TD>
		<TD WIDTH=17>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>C</B></FONT></P>
		</TD>
		<TD WIDTH=18>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>S</B></FONT></P>
		</TD>
		<TD WIDTH=16>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>G</B></FONT></P>
		</TD>
		<TD WIDTH=17>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>R</B></FONT></P>
		</TD>
		<TD WIDTH=17>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>E</B></FONT></P>
		</TD>
		<TD WIDTH=17>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>J</B></FONT></P>
		</TD>
		<TD WIDTH=17>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>C</B></FONT></P>
		</TD>
		<TD WIDTH=17>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>S</B></FONT></P>
		</TD>
		<TD WIDTH=33>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
			</P>
		</TD>
		<TD WIDTH=33>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
			</P>
		</TD>
		<TD WIDTH=32>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
			</P>
		</TD>
	</TR>
	<TR>
		<TD WIDTH=43 HEIGHT=22>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">2.10</P>
		</TD>
		<TD WIDTH=16>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>O</B></FONT></P>
		</TD>
		<TD WIDTH=17>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>O</B></FONT></P>
		</TD>
		<TD WIDTH=17>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>O*</B></FONT></P>
		</TD>
		<TD WIDTH=17>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>O*</B></FONT></P>
		</TD>
		<TD WIDTH=17>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>O*</B></FONT></P>
		</TD>
		<TD WIDTH=18>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>O</B></FONT></P>
		</TD>
		<TD WIDTH=16>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>N</B></FONT></P>
		</TD>
		<TD WIDTH=17>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>G</B></FONT></P>
		</TD>
		<TD WIDTH=17>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>N*</B></FONT></P>
		</TD>
		<TD WIDTH=17>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>N*</B></FONT></P>
		</TD>
		<TD WIDTH=17>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
		</TD>
		<TD WIDTH=17>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>H</B></FONT></P>
		</TD>
		<TD WIDTH=33>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
		</TD>
		<TD WIDTH=33>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
		</TD>
		<TD WIDTH=32>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
		</TD>
	</TR>
	<TR>
		<TD WIDTH=43 HEIGHT=22>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">2.11</P>
		</TD>
		<TD WIDTH=16>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>O</B></FONT></P>
		</TD>
		<TD WIDTH=17>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>O</B></FONT></P>
		</TD>
		<TD WIDTH=17>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>O</B></FONT></P>
		</TD>
		<TD WIDTH=17>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>O*</B></FONT></P>
		</TD>
		<TD WIDTH=17>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>O*</B></FONT></P>
		</TD>
		<TD WIDTH=18>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>O</B></FONT></P>
		</TD>
		<TD WIDTH=16>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>N</B></FONT></P>
		</TD>
		<TD WIDTH=17>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>G</B></FONT></P>
		</TD>
		<TD WIDTH=17>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>N*</B></FONT></P>
		</TD>
		<TD WIDTH=17>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>N*</B></FONT></P>
		</TD>
		<TD WIDTH=17>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
		</TD>
		<TD WIDTH=17>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>H</B></FONT></P>
		</TD>
		<TD WIDTH=33>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
		</TD>
		<TD WIDTH=33>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
		</TD>
		<TD WIDTH=32>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
		</TD>
	</TR>
	<TR>
		<TD WIDTH=43 HEIGHT=22>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">2.12</P>
		</TD>
		<TD WIDTH=16>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>O</B></FONT></P>
		</TD>
		<TD WIDTH=17>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>O</B></FONT></P>
		</TD>
		<TD WIDTH=17>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>O</B></FONT></P>
		</TD>
		<TD WIDTH=17>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>O*</B></FONT></P>
		</TD>
		<TD WIDTH=17>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>O</B></FONT></P>
		</TD>
		<TD WIDTH=18>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>O</B></FONT></P>
		</TD>
		<TD WIDTH=16>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>N</B></FONT></P>
		</TD>
		<TD WIDTH=17>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>G</B></FONT></P>
		</TD>
		<TD WIDTH=17>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>N</B></FONT></P>
		</TD>
		<TD WIDTH=17>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>N*</B></FONT></P>
		</TD>
		<TD WIDTH=17>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
		</TD>
		<TD WIDTH=17>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>H</B></FONT></P>
		</TD>
		<TD WIDTH=33>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
		</TD>
		<TD WIDTH=33>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
		</TD>
		<TD WIDTH=32>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
		</TD>
	</TR>
	<TR>
		<TD WIDTH=43 HEIGHT=22>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">3.00</P>
		</TD>
		<TD WIDTH=16>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>O</B></FONT></P>
		</TD>
		<TD WIDTH=17>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>O</B></FONT></P>
		</TD>
		<TD WIDTH=17>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>O</B></FONT></P>
		</TD>
		<TD WIDTH=17>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>O*</B></FONT></P>
		</TD>
		<TD WIDTH=17>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>O*</B></FONT></P>
		</TD>
		<TD WIDTH=18>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>O</B></FONT></P>
		</TD>
		<TD WIDTH=16>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>N</B></FONT></P>
		</TD>
		<TD WIDTH=17>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>N</B></FONT></P>
		</TD>
		<TD WIDTH=17>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>N</B></FONT></P>
		</TD>
		<TD WIDTH=17>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>N*</B></FONT></P>
		</TD>
		<TD WIDTH=17>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>N*</B></FONT></P>
		</TD>
		<TD WIDTH=17>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>N</B></FONT></P>
		</TD>
		<TD WIDTH=33>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
		</TD>
		<TD WIDTH=33>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>C**</B></FONT></P>
		</TD>
		<TD WIDTH=32>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
		</TD>
	</TR>
	<TR>
		<TD WIDTH=43 HEIGHT=22>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">3.01</P>
		</TD>
		<TD WIDTH=16>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>O</B></FONT></P>
		</TD>
		<TD WIDTH=17>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>O</B></FONT></P>
		</TD>
		<TD WIDTH=17>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>O</B></FONT></P>
		</TD>
		<TD WIDTH=17>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>O*</B></FONT></P>
		</TD>
		<TD WIDTH=17>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>O</B></FONT></P>
		</TD>
		<TD WIDTH=18>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>O</B></FONT></P>
		</TD>
		<TD WIDTH=16>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>N</B></FONT></P>
		</TD>
		<TD WIDTH=17>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>N</B></FONT></P>
		</TD>
		<TD WIDTH=17>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>N</B></FONT></P>
		</TD>
		<TD WIDTH=17>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>N*</B></FONT></P>
		</TD>
		<TD WIDTH=17>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>N*</B></FONT></P>
		</TD>
		<TD WIDTH=17>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>N</B></FONT></P>
		</TD>
		<TD WIDTH=33>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
		</TD>
		<TD WIDTH=33>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>C**</B></FONT></P>
		</TD>
		<TD WIDTH=32>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
		</TD>
	</TR>
	<TR>
		<TD WIDTH=43 HEIGHT=21>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">3.02</P>
		</TD>
		<TD WIDTH=16>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>O</B></FONT></P>
		</TD>
		<TD WIDTH=17>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>O</B></FONT></P>
		</TD>
		<TD WIDTH=17>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>O</B></FONT></P>
		</TD>
		<TD WIDTH=17>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>O</B></FONT></P>
		</TD>
		<TD WIDTH=17>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>O</B></FONT></P>
		</TD>
		<TD WIDTH=18>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>O</B></FONT></P>
		</TD>
		<TD WIDTH=16>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>N</B></FONT></P>
		</TD>
		<TD WIDTH=17>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>N</B></FONT></P>
		</TD>
		<TD WIDTH=17>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>N</B></FONT></P>
		</TD>
		<TD WIDTH=17>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>N</B></FONT></P>
		</TD>
		<TD WIDTH=17>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>N</B></FONT></P>
		</TD>
		<TD WIDTH=17>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>N</B></FONT></P>
		</TD>
		<TD WIDTH=33>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
		</TD>
		<TD WIDTH=33>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>C**</B></FONT></P>
		</TD>
		<TD WIDTH=32>
			<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
		</TD>
	</TR>
</TABLE>
<P CLASS="western" ALIGN=CENTER STYLE="margin-bottom: 0in"><FONT COLOR="#333333"><FONT FACE="Courier New, serif"><B>G</B></FONT></FONT><FONT COLOR="#333333">:
GPS, </FONT><FONT COLOR="#333333"><FONT FACE="Courier New, serif"><B>R</B></FONT></FONT><FONT COLOR="#333333">:
GLONASS, </FONT><FONT COLOR="#333333"><FONT FACE="Courier New, serif"><B>E</B></FONT></FONT><FONT COLOR="#333333">:
Galileo, </FONT><FONT COLOR="#333333"><FONT FACE="Courier New, serif"><B>J</B></FONT></FONT><FONT COLOR="#333333">:
QZSS, </FONT><FONT COLOR="#333333"><FONT FACE="Courier New, serif"><B>C</B></FONT></FONT><FONT COLOR="#333333">:
BeiDou, </FONT><FONT COLOR="#333333"><FONT FACE="Courier New, serif"><B>S</B></FONT></FONT><FONT COLOR="#333333">:
SBAS</FONT></P>
<P CLASS="western" ALIGN=CENTER STYLE="margin-bottom: 0in"><FONT COLOR="#333333"><FONT FACE="Courier New, serif"><B>-:
</B></FONT></FONT><FONT COLOR="#333333">not supported</FONT><FONT COLOR="#333333"><FONT FACE="Courier New, serif"><B>,
O,N,G,H</B></FONT></FONT><FONT COLOR="#333333">: supported as RINEX
file type</FONT></P>
<P CLASS="western" ALIGN=CENTER STYLE="margin-bottom: 0in"><FONT COLOR="#333333"><FONT FACE="Courier New, serif"><B>*</B></FONT></FONT><FONT COLOR="#333333">
RTKLIB extensions (QZSS extensions are based on JAXA </FONT><FONT COLOR="#333333"><SUP>[60][61]</SUP></FONT><FONT COLOR="#333333">),
</FONT><FONT COLOR="#333333"><FONT FACE="Courier New, serif"><B>**</B></FONT></FONT><FONT COLOR="#333333">
read only,</FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
<BR>
</P>
<H2 CLASS="western" STYLE="page-break-before: always"><A NAME="__RefHeading__24437_755379278"></A><A NAME="_Toc352540082"></A>
D.2	Supported Receiver Messages</H2>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in">Supported RTCM 2, RTCM 3, BINEX and
receivers' proprietary messages by RTKLIB are shown in the following
table. 
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<TABLE WIDTH=595 BORDER=1 BORDERCOLOR="#00000a" CELLPADDING=2 CELLSPACING=1 FRAME=HSIDES RULES=ROWS>
	<COL WIDTH=69>
	<COL WIDTH=120>
	<COL WIDTH=94>
	<COL WIDTH=75>
	<COL WIDTH=60>
	<COL WIDTH=67>
	<COL WIDTH=74>
	<THEAD>
		<TR>
			<TD ROWSPAN=2 WIDTH=69 HEIGHT=13>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Format</P>
			</TD>
			<TD COLSPAN=6 WIDTH=515>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Data
				Message Types</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=120>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="margin-bottom: 0in; widows: 0; orphans: 0">
				Raw Observation</P>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Data</P>
			</TD>
			<TD WIDTH=94>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="margin-bottom: 0in; widows: 0; orphans: 0">
				Satellite</P>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Ephemerides</P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="margin-bottom: 0in; widows: 0; orphans: 0">
				ION/UTC</P>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Parameters</P>
			</TD>
			<TD WIDTH=60>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="margin-bottom: 0in; widows: 0; orphans: 0">
				Antenna</P>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Info</P>
			</TD>
			<TD WIDTH=67>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="margin-bottom: 0in; widows: 0; orphans: 0">
				SBAS</P>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Messages</P>
			</TD>
			<TD WIDTH=74>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Others</P>
			</TD>
		</TR>
	</THEAD>
	<TBODY>
		<TR>
			<TD WIDTH=69>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="margin-bottom: 0in; widows: 0; orphans: 0">
				RTCM 2</P>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><SUP>[16]</SUP></P>
			</TD>
			<TD WIDTH=120>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>18,19</B></FONT></P>
			</TD>
			<TD WIDTH=94>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>17</B></FONT></P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
			<TD WIDTH=60>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>3,22</B></FONT></P>
			</TD>
			<TD WIDTH=67>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
			<TD WIDTH=74>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="margin-bottom: 0in; widows: 0; orphans: 0">
				<FONT FACE="Courier New, serif"><B>1*,9*,</B></FONT></P>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>14,16</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=69>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="margin-bottom: 0in; widows: 0; orphans: 0">
				RTCM 3</P>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><SUP>[17][18]</SUP></P>
			</TD>
			<TD WIDTH=120>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>see
				below</B></FONT></P>
			</TD>
			<TD WIDTH=94>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>see
				below</B></FONT></P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
			<TD WIDTH=60>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>see
				below</B></FONT></P>
			</TD>
			<TD WIDTH=67>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
			<TD WIDTH=74>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>see
				below</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=69>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="margin-bottom: 0in; widows: 0; orphans: 0">
				BINEX</P>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="margin-bottom: 0in; widows: 0; orphans: 0">
				<SUP>[19]</SUP></P>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>**</B></FONT></P>
			</TD>
			<TD WIDTH=120>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="margin-bottom: 0in; widows: 0; orphans: 0">
				<FONT FACE="Courier New, serif"><B>0x7f-05</B></FONT></P>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>(Trimble
				NetR8)</B></FONT></P>
			</TD>
			<TD WIDTH=94>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>0x01-01,
				0x01-02, 0x01-03, 0x01-04, 0x01-06</B></FONT></P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
			<TD WIDTH=60>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
			<TD WIDTH=67>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
			<TD WIDTH=74>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=69>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="margin-bottom: 0in; widows: 0; orphans: 0">
				NovAtel</P>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="margin-bottom: 0in; widows: 0; orphans: 0">
				OEM4/V/6</P>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><SUP>[41][42]</SUP></P>
			</TD>
			<TD WIDTH=120>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="margin-bottom: 0in; widows: 0; orphans: 0">
				<FONT FACE="Courier New, serif"><B>RANGEB,</B></FONT></P>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>RANGECMPB</B></FONT></P>
			</TD>
			<TD WIDTH=94>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="margin-bottom: 0in; widows: 0; orphans: 0">
				<FONT FACE="Courier New, serif"><B>RAWEPHEMB,<BR>GLO-</B></FONT></P>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="margin-bottom: 0in; widows: 0; orphans: 0">
				<FONT FACE="Courier New, serif"><B>EPHEMERISB, QZSS-</B></FONT></P>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="margin-bottom: 0in; widows: 0; orphans: 0">
				<FONT FACE="Courier New, serif"><B>RAWEPHEMB, GAL-</B></FONT></P>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>EPHEMERISB</B></FONT></P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>IONUTCB,
				QZSS- IONUTCB, GALIONOB,<BR>GALCLOCKB</B></FONT></P>
			</TD>
			<TD WIDTH=60>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
			<TD WIDTH=67>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>RAWWAAS-
				FRAMEB, RAWSBAS- FRAMEB, QZSSRAW- SUBFRAMEB</B></FONT></P>
			</TD>
			<TD WIDTH=74>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=69>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="margin-bottom: 0in; widows: 0; orphans: 0">
				NovAtel<BR>OEM3</P>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><SUP>[43]</SUP></P>
			</TD>
			<TD WIDTH=120>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="margin-bottom: 0in; widows: 0; orphans: 0">
				<FONT FACE="Courier New, serif"><B>RGEB,</B></FONT></P>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>RGED</B></FONT></P>
			</TD>
			<TD WIDTH=94>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>REPB</B></FONT></P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="margin-bottom: 0in; widows: 0; orphans: 0">
				<FONT FACE="Courier New, serif"><B>IONB,</B></FONT></P>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>UTCB</B></FONT></P>
			</TD>
			<TD WIDTH=60>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
			<TD WIDTH=67>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>FRMB</B></FONT></P>
			</TD>
			<TD WIDTH=74>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=69>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="margin-bottom: 0in; widows: 0; orphans: 0">
				u-blox</P>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="margin-bottom: 0in; widows: 0; orphans: 0">
				LEA-4T/5T/</P>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">6T
				<SUP>[44]</SUP></P>
			</TD>
			<TD WIDTH=120>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="margin-bottom: 0in; widows: 0; orphans: 0">
				<FONT FACE="Courier New, serif"><B>UBX</B></FONT></P>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>RXM-RAW</B></FONT></P>
			</TD>
			<TD WIDTH=94>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>UBX<BR>RXM-SFRB</B></FONT></P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>UBX<BR>RXM-SFRB</B></FONT></P>
			</TD>
			<TD WIDTH=60>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
			<TD WIDTH=67>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>UBX<BR>RXM-SFRB</B></FONT></P>
			</TD>
			<TD WIDTH=74>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=69>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="margin-bottom: 0in; widows: 0; orphans: 0">
				NovAtel<BR>Superstar II</P>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><SUP>[45]</SUP></P>
			</TD>
			<TD WIDTH=120>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>ID#23</B></FONT></P>
			</TD>
			<TD WIDTH=94>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>ID#22</B></FONT></P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
			<TD WIDTH=60>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
			<TD WIDTH=67>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>ID#67</B></FONT></P>
			</TD>
			<TD WIDTH=74>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="margin-bottom: 0in; widows: 0; orphans: 0">
				<FONT FACE="Courier New, serif"><B>ID#20,</B></FONT></P>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>ID#21</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=69>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="margin-bottom: 0in; widows: 0; orphans: 0">
				Hemisphere<BR>Crescent,</P>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="margin-bottom: 0in; widows: 0; orphans: 0">
				Eclipse</P>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><SUP>[46][47]</SUP></P>
			</TD>
			<TD WIDTH=120>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="margin-bottom: 0in; widows: 0; orphans: 0">
				<FONT FACE="Courier New, serif"><B>bin 96,</B></FONT></P>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>bin
				76</B></FONT></P>
			</TD>
			<TD WIDTH=94>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>bin
				95</B></FONT></P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>bin
				94</B></FONT></P>
			</TD>
			<TD WIDTH=60>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
			<TD WIDTH=67>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>bin
				80</B></FONT></P>
			</TD>
			<TD WIDTH=74>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=69>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="margin-bottom: 0in; widows: 0; orphans: 0">
				SkyTraq</P>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="margin-bottom: 0in; widows: 0; orphans: 0">
				S1315F</P>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><SUP>[48][49]</SUP></P>
			</TD>
			<TD WIDTH=120>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>msg
				0xDD<BR>(221)</B></FONT></P>
			</TD>
			<TD WIDTH=94>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>msg
				0xE0<BR>(224)</B></FONT></P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>msg
				0xE0<BR>(224)</B></FONT></P>
			</TD>
			<TD WIDTH=60>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
			<TD WIDTH=67>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
			<TD WIDTH=74>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>msg
				0xDC<BR>(220)</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=69>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="margin-bottom: 0in; widows: 0; orphans: 0">
				Furuno<BR>GW-10-II/III</P>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><SUP>[50]</SUP></P>
			</TD>
			<TD WIDTH=120>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>msg
				0x08</B></FONT></P>
			</TD>
			<TD WIDTH=94>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>msg
				0x27</B></FONT></P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>msg
				0x27</B></FONT></P>
			</TD>
			<TD WIDTH=60>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
			<TD WIDTH=67>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>msg
				0x27</B></FONT></P>
			</TD>
			<TD WIDTH=74>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>msg
				0x20</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=69>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="margin-bottom: 0in; widows: 0; orphans: 0">
				JAVAD</P>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="margin-bottom: 0in; widows: 0; orphans: 0">
				GRIL/GRIES</P>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><SUP>[51][52][53][54]</SUP></P>
			</TD>
			<TD WIDTH=120>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>[RC],[rc],[CR],
				[cr],[PC],[pc], [CP],[cp],[DC], [cd],[EC],[CE], [FC],[R1],[r1],
				[1R],[1r],[P1], [p1],[1P],[1p], [D1],[1d],[E1], [1E],[F1],[R2],
				[r2],[2R],[2r], [P2],[p2],[2P], [2p],[D2],[2d], [E2],[2E],[F2],
				[R3],[r3],[3R], [3r],[P3],[p3], [3P],[3p],[D3], [3d],[E3],[3E],
				[F3],[R5],[r5], [5R],[5r],[P5], [p5],[5P],[5p], [D5],[5d],[E5],
				[5E],[F5],[Rl], [rl],[lR],[lr], [Pl],[pl],[lP],  [lp],[Dl],[ld],
				[El],[lE],[Fl], [TC]</B></FONT></P>
			</TD>
			<TD WIDTH=94>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>[GE],[NE],
				[EN],[WE], [QE]</B></FONT></P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>[UO],[NU],
				[EU],[WU], [QU],[IO]</B></FONT></P>
			</TD>
			<TD WIDTH=60>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
			<TD WIDTH=67>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>[WD]</B></FONT></P>
			</TD>
			<TD WIDTH=74>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>[~~],[::],
				[RD],[ST], [NN]</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=69>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="margin-bottom: 0in; widows: 0; orphans: 0">
				NVS</P>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="margin-bottom: 0in; widows: 0; orphans: 0">
				NV08C</P>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><SUP>[55][56]</SUP></P>
			</TD>
			<TD WIDTH=120>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>msg
				F5h</B></FONT></P>
			</TD>
			<TD WIDTH=94>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>msg
				F7h</B></FONT></P>
			</TD>
			<TD WIDTH=75>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="margin-bottom: 0in; widows: 0; orphans: 0">
				<FONT FACE="Courier New, serif"><B>msg 4Ah,</B></FONT></P>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>msg
				4Bh</B></FONT></P>
			</TD>
			<TD WIDTH=60>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
			<TD WIDTH=67>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
			<TD WIDTH=74>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
		</TR>
	</TBODY>
</TABLE>
<P CLASS="western" ALIGN=CENTER STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
<FONT FACE="Courier New, serif"><B>*</B></FONT> Only support to read,
DGPS correction is not supported</P>
<P CLASS="western" ALIGN=CENTER STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
<FONT FACE="Courier New, serif"><B>**</B></FONT> Only big-endian,
forward and regular CRC messages</P>
<P CLASS="western" ALIGN=CENTER STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
<BR>
</P>
<P CLASS="western" ALIGN=CENTER STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
<BR>
</P>
<P CLASS="western" ALIGN=CENTER STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
Supported RTCM 3 Message Types</P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
<FONT FACE="Courier New, serif">------------------------------------------------------------------------------</FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
     <FONT FACE="Courier New, serif"><B>Message         GPS    
GLOASS    Galileo    QZSS     BeiDou     SBAS</B></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
<FONT FACE="Courier New, serif">------------------------------------------------------------------------------</FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
 <FONT FACE="Courier New, serif"><B>OBS Compact L1     1001~    
1009~       -         -         -         -</B></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
     <FONT FACE="Courier New, serif"><B>Full    L1     1002      1010
       -         -         -         -</B></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
     <FONT FACE="Courier New, serif"><B>Compact L1/2   1003~    
1011~       -         -         -         -</B></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
     <FONT FACE="Courier New, serif"><B>Full    L1/2   1004      1012
       -         -         -         -</B></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
 
</P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
 <FONT FACE="Courier New, serif"><B>Ephemeris          1019      1020
     1045*     1044*       -         -</B></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
                      <FONT FACE="Courier New, serif"><B>-         - 
     1046*       -         -         -</B></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
 
</P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
 <FONT FACE="Courier New, serif"><B>MSM 1              1071~    
1081~     1091~     1111*~    1121*~    1101*~</B></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
     <FONT FACE="Courier New, serif"><B>2              1072~    
1082~     1092~     1112*~    1122*~    1102*~</B></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
     <FONT FACE="Courier New, serif"><B>3              1073~    
1083~     1093~     1113*~    1123*~    1103*~</B></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
     <FONT FACE="Courier New, serif"><B>4              1074      1084
     1094      1114*     1124*     1104*</B></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
     <FONT FACE="Courier New, serif"><B>5              1075      1085
     1095      1115*     1125*     1105*</B></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
     <FONT FACE="Courier New, serif"><B>6              1076      1086
     1096      1116*     1126*     1106*</B></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
     <FONT FACE="Courier New, serif"><B>7              1077      1087
     1097      1117*     1127*     1107*</B></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
 
</P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
 <FONT FACE="Courier New, serif"><B>SSR Orbit Corr.    1057      1063
     1240*     1246*       -         -</B></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
     <FONT FACE="Courier New, serif"><B>Clock Corr.    1058      1064
     1241*     1247*       -         -</B></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
     <FONT FACE="Courier New, serif"><B>Code Bias      1059      1065
     1242*     1248*       -         -</B></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
     <FONT FACE="Courier New, serif"><B>Combined       1060      1066
     1243*     1249*       -         -</B></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
     <FONT FACE="Courier New, serif"><B>URA            1061      1067
     1244*     1250*       -         -</B></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
     <FONT FACE="Courier New, serif"><B>HR-Clock       1062      1068
     1245*     1251*       -         -</B></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
 
</P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
 <FONT FACE="Courier New, serif"><B>Antenna Info       1005 1006 1007
1008 1033</B></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
<FONT FACE="Courier New, serif">------------------------------------------------------------------------------</FONT></P>
<P CLASS="western" ALIGN=CENTER STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
<FONT FACE="Courier New, serif"><B>* draft, ~ only encode</B></FONT></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
<BR>
</P>
<H2 CLASS="western" STYLE="page-break-before: always"><A NAME="__RefHeading__24439_755379278"></A><A NAME="_Toc352540083"></A>
D.3	Supported Signal IDs/Observation Types</H2>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in">Supported signal IDs/observation types
by RTKLIB are shown in the following table. The table also indicate
the correspondent RINEX 2 and RINEX 3 observation types, RTCM 3 MSM
signal IDs and BINEX observation code IDs. For RTCM 2, RTCM3 and
RINEX to RINEX conversion by RTKCONV and CONVBIN, RTCM 2 and BINEX to
RTCM 3 conversion by STRSVR and STR2STR, the table is used as well.</P>
<P STYLE="margin-bottom: 0in"> 
</P>
<TABLE WIDTH=581 BORDER=1 BORDERCOLOR="#00000a" CELLPADDING=7 CELLSPACING=1 FRAME=HSIDES RULES=ROWS>
	<COL WIDTH=57>
	<COL WIDTH=50>
	<COL WIDTH=107>
	<COL WIDTH=48>
	<COL WIDTH=50>
	<COL WIDTH=50>
	<COL WIDTH=50>
	<COL WIDTH=49>
	<THEAD>
		<TR>
			<TD WIDTH=57 HEIGHT=7>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">System</P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Freq.</P>
			</TD>
			<TD WIDTH=107>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Channel
				or Code</P>
			</TD>
			<TD WIDTH=48>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Signal
				ID</P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="margin-bottom: 0in; widows: 0; orphans: 0">
				RINEX 2</P>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">*1</P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="margin-bottom: 0in; widows: 0; orphans: 0">
				RINEX 3</P>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">*2</P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">RTCM
				3 *3</P>
			</TD>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="margin-bottom: 0in; widows: 0; orphans: 0">
				BINEX</P>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">*4</P>
			</TD>
		</TR>
	</THEAD>
	<TBODY>
		<TR>
			<TD ROWSPAN=22 WIDTH=57>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">GPS</P>
			</TD>
			<TD ROWSPAN=9 WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">L1</P>
			</TD>
			<TD WIDTH=107>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">C/A</P>
			</TD>
			<TD WIDTH=48>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>1C</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>C1/CA*</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>1C</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>2</B></FONT></P>
			</TD>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>0,1</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=107>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">L1C(D)</P>
			</TD>
			<TD WIDTH=48>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>1S</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>1S</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>30</B></FONT></P>
			</TD>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=107>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">L1C(P)</P>
			</TD>
			<TD WIDTH=48>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>1L</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>1L</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>31</B></FONT></P>
			</TD>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=107>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">L1C(D+P)</P>
			</TD>
			<TD WIDTH=48>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>1X</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>CB*</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>1X</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>32</B></FONT></P>
			</TD>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>6</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=107>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">P</P>
			</TD>
			<TD WIDTH=48>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>1P</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>1P</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>3</B></FONT></P>
			</TD>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>2</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=107>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="margin-bottom: 0in; widows: 0; orphans: 0">
				Z-tracking and</P>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">similar
				(AS on)</P>
			</TD>
			<TD WIDTH=48>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>1W</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>P1/C1*</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>1W</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>4</B></FONT></P>
			</TD>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>3</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=107>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Y</P>
			</TD>
			<TD WIDTH=48>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>1Y</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>1Y</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>5</B></FONT></P>
			</TD>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>4</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=107>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">M</P>
			</TD>
			<TD WIDTH=48>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>1M</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>1M</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>6</B></FONT></P>
			</TD>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>5</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=107>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">codeless</P>
			</TD>
			<TD WIDTH=48>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>1N</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>1N</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>7</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD ROWSPAN=10 WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">L2</P>
			</TD>
			<TD WIDTH=107>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">C/A</P>
			</TD>
			<TD WIDTH=48>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>2C</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>2C</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>8</B></FONT></P>
			</TD>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>11</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=107>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="margin-bottom: 0in; widows: 0; orphans: 0">
				L1(C/A)+(P2-P1)</P>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">(semi-codeless)</P>
			</TD>
			<TD WIDTH=48>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>2D</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>2D</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>12</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=107>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">L2C(M)</P>
			</TD>
			<TD WIDTH=48>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>2S</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>2S</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>15</B></FONT></P>
			</TD>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>13</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=107>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">L2C(L)</P>
			</TD>
			<TD WIDTH=48>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>2L</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>2L</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>16</B></FONT></P>
			</TD>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>14</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=107>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">L2C(M+L)</P>
			</TD>
			<TD WIDTH=48>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>2X</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>C2/CC*</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>2X</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>17</B></FONT></P>
			</TD>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>15</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=107>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">P</P>
			</TD>
			<TD WIDTH=48>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>2P</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>2P</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>9</B></FONT></P>
			</TD>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>16</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=107>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="margin-bottom: 0in; widows: 0; orphans: 0">
				Z-tracking and</P>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">similar
				(AS on)</P>
			</TD>
			<TD WIDTH=48>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>2W</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>P2</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>2W</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>10</B></FONT></P>
			</TD>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>10,17</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=107>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Y</P>
			</TD>
			<TD WIDTH=48>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>2Y</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>2Y</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>11</B></FONT></P>
			</TD>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>18</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=107>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">M</P>
			</TD>
			<TD WIDTH=48>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>2M</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>2M</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>12</B></FONT></P>
			</TD>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>19</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=107>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">codeless</P>
			</TD>
			<TD WIDTH=48>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>2N</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>2N</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>20</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD ROWSPAN=3 WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">L5</P>
			</TD>
			<TD WIDTH=107>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">I</P>
			</TD>
			<TD WIDTH=48>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>5I</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>5I</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>22</B></FONT></P>
			</TD>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>24</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=107>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Q</P>
			</TD>
			<TD WIDTH=48>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>5Q</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>5Q</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>23</B></FONT></P>
			</TD>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>25</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=107>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">I+Q</P>
			</TD>
			<TD WIDTH=48>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>5X</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>C5</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>5X</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>24</B></FONT></P>
			</TD>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>23,26</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD ROWSPAN=7 WIDTH=57>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">GLONASS</P>
			</TD>
			<TD ROWSPAN=2 WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">G1</P>
			</TD>
			<TD WIDTH=107>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">C/A</P>
			</TD>
			<TD WIDTH=48>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>1C</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>C1/CA*</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>1C</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>2</B></FONT></P>
			</TD>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>0,1</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=107>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">P</P>
			</TD>
			<TD WIDTH=48>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>1P</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>P1/C1*</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>1P</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>3</B></FONT></P>
			</TD>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>2</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD ROWSPAN=2 WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">G2</P>
			</TD>
			<TD WIDTH=107>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">C/A</P>
			</TD>
			<TD WIDTH=48>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>2C</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>C2/CD*</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>2C</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>8</B></FONT></P>
			</TD>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>10,11</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=107>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">P</P>
			</TD>
			<TD WIDTH=48>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>2P</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>P2</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>2P</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>9</B></FONT></P>
			</TD>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>12</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD ROWSPAN=3 WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">G3</P>
			</TD>
			<TD WIDTH=107>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">I</P>
			</TD>
			<TD WIDTH=48>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>3I</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>3I</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>11</B></FONT></P>
			</TD>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>14</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=107>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Q</P>
			</TD>
			<TD WIDTH=48>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>3Q</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>3Q</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>12</B></FONT></P>
			</TD>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>15</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=107>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">I+Q</P>
			</TD>
			<TD WIDTH=48>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>3X</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>3X</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>13</B></FONT></P>
			</TD>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>13,16</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD ROWSPAN=19 WIDTH=57>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Galileo</P>
			</TD>
			<TD ROWSPAN=5 WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">E1</P>
			</TD>
			<TD WIDTH=107>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">A
				PRS</P>
			</TD>
			<TD WIDTH=48>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>1A</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>1A</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>3</B></FONT></P>
			</TD>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>1</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=107>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">B
				I/NAV OS/CS/SoL</P>
			</TD>
			<TD WIDTH=48>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>1B</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>1B</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>4</B></FONT></P>
			</TD>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>2</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=107>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">C</P>
			</TD>
			<TD WIDTH=48>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>1C</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>1C</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>2</B></FONT></P>
			</TD>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>0,3</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=107>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">B+C</P>
			</TD>
			<TD WIDTH=48>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>1X</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>C1</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>1X</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>5</B></FONT></P>
			</TD>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>4</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=107>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">A+B+C</P>
			</TD>
			<TD WIDTH=48>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>1Z</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>1Z</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>6</B></FONT></P>
			</TD>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>5</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD ROWSPAN=3 WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">E5a</P>
			</TD>
			<TD WIDTH=107>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">I
				F/NAV OS</P>
			</TD>
			<TD WIDTH=48>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>5I</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>5I</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>22</B></FONT></P>
			</TD>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>7</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=107>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Q
				no data</P>
			</TD>
			<TD WIDTH=48>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>5Q</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>5Q</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>23</B></FONT></P>
			</TD>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>8</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=107>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">I+Q</P>
			</TD>
			<TD WIDTH=48>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>5X</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>C5</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>5X</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>24</B></FONT></P>
			</TD>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>6,9</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD ROWSPAN=3 WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">E5b</P>
			</TD>
			<TD WIDTH=107>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">I
				I/NAV OS/CS/SoL</P>
			</TD>
			<TD WIDTH=48>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>7I</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>7I</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>14</B></FONT></P>
			</TD>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>11</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=107>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Q
				no data</P>
			</TD>
			<TD WIDTH=48>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>7Q</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>7Q</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>15</B></FONT></P>
			</TD>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>12</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=107>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">I+Q</P>
			</TD>
			<TD WIDTH=48>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>7X</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>C7</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>7X</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>16</B></FONT></P>
			</TD>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>10,13</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD ROWSPAN=3 WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">E5a+E5b</P>
			</TD>
			<TD WIDTH=107>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">I</P>
			</TD>
			<TD WIDTH=48>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>8I</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>8I</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>18</B></FONT></P>
			</TD>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>15</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=107>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Q</P>
			</TD>
			<TD WIDTH=48>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>8Q</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>8Q</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>19</B></FONT></P>
			</TD>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>16</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=107>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">I+Q</P>
			</TD>
			<TD WIDTH=48>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>8X</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>C8</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>8X</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>20</B></FONT></P>
			</TD>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>14,17</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD ROWSPAN=5 WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">E6</P>
			</TD>
			<TD WIDTH=107>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">A
				PRS</P>
			</TD>
			<TD WIDTH=48>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>6A</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>6A</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>9</B></FONT></P>
			</TD>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>19</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=107>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">B
				C/NAV CS</P>
			</TD>
			<TD WIDTH=48>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>6B</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>6B</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>10</B></FONT></P>
			</TD>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>20</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=107>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">C
				no data</P>
			</TD>
			<TD WIDTH=48>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>6C</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>6C</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>8</B></FONT></P>
			</TD>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>21</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=107>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">B+C</P>
			</TD>
			<TD WIDTH=48>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>6X</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>C6</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>6X</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>11</B></FONT></P>
			</TD>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>18,22</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=107>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">A+B+C</P>
			</TD>
			<TD WIDTH=48>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>6Z</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>6Z</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>12</B></FONT></P>
			</TD>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>23</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD ROWSPAN=14 WIDTH=57>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">QZSS</P>
			</TD>
			<TD ROWSPAN=5 WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">L1</P>
			</TD>
			<TD WIDTH=107>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">C/A</P>
			</TD>
			<TD WIDTH=48>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>1C</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>C1/CA*</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>1C</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>2</B></FONT></P>
			</TD>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>0,1</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=107>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">L1C(D)</P>
			</TD>
			<TD WIDTH=48>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>1S</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>1S</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>30</B></FONT></P>
			</TD>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>2</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=107>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">L1C(P)</P>
			</TD>
			<TD WIDTH=48>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>1L</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>1L</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>31</B></FONT></P>
			</TD>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>3</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=107>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">L1C(D+P)</P>
			</TD>
			<TD WIDTH=48>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>1X</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>CB*</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>1X</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>32</B></FONT></P>
			</TD>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>4</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=107>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">L1-SAIF</P>
			</TD>
			<TD WIDTH=48>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>1Z</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>1Z</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>6</B></FONT></P>
			</TD>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>30</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD ROWSPAN=3 WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">L2</P>
			</TD>
			<TD WIDTH=107>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">L2C(M)</P>
			</TD>
			<TD WIDTH=48>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>2S</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>2S</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>15</B></FONT></P>
			</TD>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>8</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=107>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">L2C(L)</P>
			</TD>
			<TD WIDTH=48>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>2L</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>2L</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>16</B></FONT></P>
			</TD>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>9</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=107>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">L2C(M+L)</P>
			</TD>
			<TD WIDTH=48>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>2X</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>C2/CC*</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>2X</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>17</B></FONT></P>
			</TD>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>7,10</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD ROWSPAN=3 WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">L5</P>
			</TD>
			<TD WIDTH=107>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">I</P>
			</TD>
			<TD WIDTH=48>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>5I</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>5I</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>22</B></FONT></P>
			</TD>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>14</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=107>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Q</P>
			</TD>
			<TD WIDTH=48>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>5Q</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>5Q</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>23</B></FONT></P>
			</TD>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>15</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=107>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">I+Q</P>
			</TD>
			<TD WIDTH=48>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>5X</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>5X</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>24</B></FONT></P>
			</TD>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>13,16</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD ROWSPAN=3 WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">LEX</P>
			</TD>
			<TD WIDTH=107>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">S</P>
			</TD>
			<TD WIDTH=48>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>6S</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>6S</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>9</B></FONT></P>
			</TD>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>20</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=107>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">L</P>
			</TD>
			<TD WIDTH=48>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>6L</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>6L</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>10</B></FONT></P>
			</TD>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>21</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=107>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">S+L</P>
			</TD>
			<TD WIDTH=48>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>6X</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>C6</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>6X</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>11</B></FONT></P>
			</TD>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>19,22</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD ROWSPAN=9 WIDTH=57>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">BeiDou</P>
			</TD>
			<TD ROWSPAN=3 WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">B1</P>
			</TD>
			<TD WIDTH=107>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">I</P>
			</TD>
			<TD WIDTH=48>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>2I</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>2I</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>2</B></FONT></P>
			</TD>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>1</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=107>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Q</P>
			</TD>
			<TD WIDTH=48>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>2Q</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>2Q</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>3</B></FONT></P>
			</TD>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>2</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=107>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">I+Q</P>
			</TD>
			<TD WIDTH=48>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>2X</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>C2</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>2X</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>4</B></FONT></P>
			</TD>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>0,3</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD ROWSPAN=3 WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">B2</P>
			</TD>
			<TD WIDTH=107>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">I</P>
			</TD>
			<TD WIDTH=48>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>7I</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>7I</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>14</B></FONT></P>
			</TD>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>5</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=107>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Q</P>
			</TD>
			<TD WIDTH=48>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>7Q</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>7Q</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>15</B></FONT></P>
			</TD>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>6</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=107>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">I+Q</P>
			</TD>
			<TD WIDTH=48>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>7X</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>C7</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>7X</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>16</B></FONT></P>
			</TD>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>4,7</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD ROWSPAN=3 WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">B3</P>
			</TD>
			<TD WIDTH=107>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">I</P>
			</TD>
			<TD WIDTH=48>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>6I</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>6I</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>8</B></FONT></P>
			</TD>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>9</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=107>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Q</P>
			</TD>
			<TD WIDTH=48>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>6Q</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>6Q</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>9</B></FONT></P>
			</TD>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>10</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=107>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">I+Q</P>
			</TD>
			<TD WIDTH=48>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>6X</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>C6</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>6X</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>10</B></FONT></P>
			</TD>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>8,11</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD ROWSPAN=4 WIDTH=57>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">SBAS</P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">L1</P>
			</TD>
			<TD WIDTH=107>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">C/A</P>
			</TD>
			<TD WIDTH=48>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>1C</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>C1/CA*</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>1C</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>2</B></FONT></P>
			</TD>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>0,1</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD ROWSPAN=3 WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">L5</P>
			</TD>
			<TD WIDTH=107>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">I</P>
			</TD>
			<TD WIDTH=48>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>5I</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>5I</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>22</B></FONT></P>
			</TD>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>7</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=107>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Q</P>
			</TD>
			<TD WIDTH=48>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>5Q</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>5Q</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>23</B></FONT></P>
			</TD>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>8</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=107>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">I+Q</P>
			</TD>
			<TD WIDTH=48>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>5X</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>C5</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>5X</B></FONT></P>
			</TD>
			<TD WIDTH=50>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>24</B></FONT></P>
			</TD>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>6,9</B></FONT></P>
			</TD>
		</TR>
	</TBODY>
</TABLE>
<P CLASS="western" ALIGN=CENTER STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
*1 pseudorange OBS TYPE <SUP>[9][10][11][12][13][14]</SUP>, *2
<SUP>[12][13][14]</SUP>, *3 RTCM MSM signal ID <SUP>[18]</SUP>,</P>
<P CLASS="western" ALIGN=CENTER STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
*4 BINEX observation code ID for message 0x7f-05 <SUP>[19]</SUP>, <FONT FACE="Courier New, serif"><B>*</B></FONT>
 RINEX 2.12</P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
<BR>
</P>
<H2 CLASS="western" STYLE="page-break-before: always"><A NAME="__RefHeading__24441_755379278"></A><A NAME="_Toc352540084"></A>
D.4	Default Priorities of Multiple Signals</H2>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in">If input observation data contain
multiple signals in a frequency, RTKLIB selects a signal for
processing by the following default priorities. To select appropriate
signal, use RINEX options or receiver dependent options described in
Appendix D.5. In user APs, to change or obtain the signal priorities,
use API<FONT FACE="Courier New, serif"><B> setcodepri() </B></FONT>or
 <FONT FACE="Courier New, serif"><B>getcodepri()</B></FONT>.</P>
<P ALIGN=LEFT STYLE="margin-bottom: 0in"><BR>
</P>
<TABLE WIDTH=582 BORDER=1 BORDERCOLOR="#00000a" CELLPADDING=7 CELLSPACING=1 FRAME=HSIDES RULES=ROWS STYLE="page-break-before: always">
	<COL WIDTH=57>
	<COL WIDTH=49>
	<COL WIDTH=29>
	<COL WIDTH=29>
	<COL WIDTH=29>
	<COL WIDTH=29>
	<COL WIDTH=29>
	<COL WIDTH=29>
	<COL WIDTH=29>
	<COL WIDTH=29>
	<COL WIDTH=29>
	<COL WIDTH=29>
	<THEAD>
		<TR>
			<TD ROWSPAN=2 WIDTH=57 HEIGHT=3>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">System</P>
			</TD>
			<TD ROWSPAN=2 WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Freq.</P>
			</TD>
			<TD COLSPAN=10 WIDTH=429>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Signal
				Priority (1: highest &gt; 10: lowest)<FONT FACE="Courier New, serif"><B>
				*</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">1</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">2</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">3</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">4</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">5</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">6</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">7</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">8</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">9</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">10</P>
			</TD>
		</TR>
	</THEAD>
	<TBODY>
		<TR>
			<TD ROWSPAN=3 WIDTH=57 HEIGHT=5>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">GPS</P>
			</TD>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">L1</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>1C</B></FONT></P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>1P</B></FONT></P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>1Y</B></FONT></P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>1W</B></FONT></P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>1M</B></FONT></P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>1N</B></FONT></P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>1S</B></FONT></P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>1L</B></FONT></P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">L2</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>2P</B></FONT></P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>2Y</B></FONT></P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>2W</B></FONT></P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>2C</B></FONT></P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>2M</B></FONT></P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>2N</B></FONT></P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>2D</B></FONT></P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>2S</B></FONT></P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>2L</B></FONT></P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>2X</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">L5</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>5I</B></FONT></P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>5Q</B></FONT></P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>5X</B></FONT></P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD ROWSPAN=3 WIDTH=57 HEIGHT=5>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">GLONASS</P>
			</TD>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">G1</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>1P</B></FONT></P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>1C</B></FONT></P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">G2</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>2P</B></FONT></P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>2C</B></FONT></P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">G3</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>3I</B></FONT></P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>3Q</B></FONT></P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>3X</B></FONT></P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD ROWSPAN=5 WIDTH=57 HEIGHT=5>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Galileo</P>
			</TD>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">E1</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>1C</B></FONT></P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>1A</B></FONT></P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>1B</B></FONT></P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>1X</B></FONT></P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>1Z</B></FONT></P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">E5a</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>5I</B></FONT></P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>5Q</B></FONT></P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>5X</B></FONT></P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">E5b</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>7I</B></FONT></P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>7Q</B></FONT></P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>7X</B></FONT></P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">E5a+E5b</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>8I</B></FONT></P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>8Q</B></FONT></P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>8X</B></FONT></P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">E6</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>6A</B></FONT></P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>6B</B></FONT></P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>6C</B></FONT></P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>6X</B></FONT></P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>6Z</B></FONT></P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD ROWSPAN=4 WIDTH=57 HEIGHT=5>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">QZSS</P>
			</TD>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">L1</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>1C</B></FONT></P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>1S</B></FONT></P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>1L</B></FONT></P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>1X</B></FONT></P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>1Z</B></FONT></P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">L2</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>2S</B></FONT></P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>2L</B></FONT></P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>2X</B></FONT></P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">L5</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>5I</B></FONT></P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>5Q</B></FONT></P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>5X</B></FONT></P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">LEX</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>6S</B></FONT></P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>6L</B></FONT></P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>6X</B></FONT></P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD ROWSPAN=3 WIDTH=57 HEIGHT=5>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">BeiDou</P>
			</TD>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">B1</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>2I</B></FONT></P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>2Q</B></FONT></P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>2X</B></FONT></P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">B2</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>7I</B></FONT></P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>7Q</B></FONT></P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>7X</B></FONT></P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">B3</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>6I</B></FONT></P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>6Q</B></FONT></P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>6X</B></FONT></P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD ROWSPAN=2 WIDTH=57 HEIGHT=4>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">SBAS</P>
			</TD>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">L1</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>1C</B></FONT></P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=49>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">L5</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>5I</B></FONT></P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>5Q</B></FONT></P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>5X</B></FONT></P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
			<TD WIDTH=29>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
		</TR>
	</TBODY>
</TABLE>
<P CLASS="western" ALIGN=CENTER STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
<FONT FACE="Courier New, serif"><B>*</B></FONT> Refer Appendix D.3
for signal IDs,</P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
<BR>
</P>
<H2 CLASS="western" STYLE="page-break-before: always"><A NAME="__RefHeading__24443_755379278"></A><A NAME="_Toc352540085"></A>
D.5	Receiver Dependent Input Options</H2>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<TABLE WIDTH=582 BORDER=1 BORDERCOLOR="#00000a" CELLPADDING=6 CELLSPACING=1 FRAME=HSIDES RULES=ROWS>
	<COL WIDTH=113>
	<COL WIDTH=83>
	<COL WIDTH=346>
	<THEAD>
		<TR>
			<TD WIDTH=113 HEIGHT=9>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Format</P>
			</TD>
			<TD WIDTH=83>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Option</P>
			</TD>
			<TD WIDTH=346>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Description</P>
			</TD>
		</TR>
	</THEAD>
	<TBODY>
		<TR>
			<TD WIDTH=113 HEIGHT=5>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">RTCM
				2</P>
			</TD>
			<TD WIDTH=83>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
			<TD WIDTH=346>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD ROWSPAN=7 WIDTH=113 HEIGHT=5>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">RTCM
				3</P>
			</TD>
			<TD WIDTH=83>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-EPHALL</B></FONT></P>
			</TD>
			<TD WIDTH=346>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>Input
				all of ephemerides</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=83>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-STA=nnn</B></FONT></P>
			</TD>
			<TD WIDTH=346>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>Input
				only messages with STAID=nnn</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=83>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-GLss</B></FONT></P>
			</TD>
			<TD WIDTH=346>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>Select
				signal ss for GPS MSM (ss=1C,1P...) * **</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=83>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-RLss</B></FONT></P>
			</TD>
			<TD WIDTH=346>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>Select
				signal ss for GLO MSM (ss=1C,1P...) * **</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=83>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-ELss</B></FONT></P>
			</TD>
			<TD WIDTH=346>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>Select
				signal ss for GAL MSM (ss=1C,1B...) * **</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=83>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-JLss</B></FONT></P>
			</TD>
			<TD WIDTH=346>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>Select
				signal ss for QZS MSM (ss=1C,2C...) * **</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=83>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-CLss</B></FONT></P>
			</TD>
			<TD WIDTH=346>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>Select
				signal ss for BDS MSM (ss=2I,7I...) * **</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD ROWSPAN=6 WIDTH=113 HEIGHT=5>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">BINEX</P>
			</TD>
			<TD WIDTH=83>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-EPHALL</B></FONT></P>
			</TD>
			<TD WIDTH=346>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>Input
				all of ephemerides</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=83>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-GLss</B></FONT></P>
			</TD>
			<TD WIDTH=346>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>Select
				signal ss for GPS (ss=1C,1P...) * **</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=83>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-RLss</B></FONT></P>
			</TD>
			<TD WIDTH=346>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>Select
				signal ss for GLO (ss=1C,1P...) * **</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=83>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-ELss</B></FONT></P>
			</TD>
			<TD WIDTH=346>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>Select
				signal ss for GAL (ss=1C,1B...) * **</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=83>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-JLss</B></FONT></P>
			</TD>
			<TD WIDTH=346>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>Select
				signal ss for QZS (ss=1C,2C...) * **</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=83>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-CLss</B></FONT></P>
			</TD>
			<TD WIDTH=346>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>Select
				signal ss for BDS (ss=2I,7I...) * **</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD ROWSPAN=5 WIDTH=113 HEIGHT=5>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">NovAtel
				OEM4/V/6</P>
			</TD>
			<TD WIDTH=83>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-EPHALL</B></FONT></P>
			</TD>
			<TD WIDTH=346>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>Input
				all of ephemerides</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=83>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-GL1P</B></FONT></P>
			</TD>
			<TD WIDTH=346>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>Select
				1P for GPS L1 (default 1C) *</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=83>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-GL2X</B></FONT></P>
			</TD>
			<TD WIDTH=346>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>Select
				2X for GPS L2 (default 2W) *</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=83>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-RL2C</B></FONT></P>
			</TD>
			<TD WIDTH=346>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>Select
				2C for GLO L2 (default 2P) *</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=83>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-EL2C</B></FONT></P>
			</TD>
			<TD WIDTH=346>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>Select
				2C for GAL L2 (default 2C) *</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=113 HEIGHT=5>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">NovAtel
				OEM3</P>
			</TD>
			<TD WIDTH=83>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
			<TD WIDTH=346>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD ROWSPAN=3 WIDTH=113 HEIGHT=5>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">u-blox
				LEA-4T/5T/6T</P>
			</TD>
			<TD WIDTH=83>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-EPHALL</B></FONT></P>
			</TD>
			<TD WIDTH=346>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>Input
				all of ephemerides</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=83>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-INVCP</B></FONT></P>
			</TD>
			<TD WIDTH=346>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>Invert
				polarity of carrier-phase</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=83>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-TADJ=tint</B></FONT></P>
			</TD>
			<TD WIDTH=346>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>Adjust
				time tags to multiples of tint (sec)</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=113 HEIGHT=5>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">NovAtel
				Superstar II</P>
			</TD>
			<TD WIDTH=83>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
			<TD WIDTH=346>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=113 HEIGHT=5>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="margin-bottom: 0in; widows: 0; orphans: 0">
				Hemisphere</P>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Crescent/Eclipse</P>
			</TD>
			<TD WIDTH=83>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-EPHALL</B></FONT></P>
			</TD>
			<TD WIDTH=346>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>Input
				all of ephemerides</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=113 HEIGHT=5>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">SkyTraq
				S1315F</P>
			</TD>
			<TD WIDTH=83>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-INVCP</B></FONT></P>
			</TD>
			<TD WIDTH=346>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>Invert
				polarity of carrier-phase</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=113 HEIGHT=5>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">Furuno
				GW-10-II/III</P>
			</TD>
			<TD WIDTH=83>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-EPHALL</B></FONT></P>
			</TD>
			<TD WIDTH=346>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>Input
				all of ephemerides</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD ROWSPAN=9 WIDTH=113 HEIGHT=5>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">JAVAD
				GRIL/GRIES</P>
			</TD>
			<TD WIDTH=83>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-EPHALL</B></FONT></P>
			</TD>
			<TD WIDTH=346>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>Input
				all of ephemerides</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=83>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-GL1W</B></FONT></P>
			</TD>
			<TD WIDTH=346>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>Select
				1W for GPS L1 (default 1C) *</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=83>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-GL1X</B></FONT></P>
			</TD>
			<TD WIDTH=346>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>Select
				1X for GPS L1 (default 1C) *</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=83>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-GL2X</B></FONT></P>
			</TD>
			<TD WIDTH=346>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>Select
				2X for GPS L2 (default 2W) *</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=83>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-RL1C</B></FONT></P>
			</TD>
			<TD WIDTH=346>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>Select
				1C for GLO L2 (default 1P) *</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=83>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-RL2C</B></FONT></P>
			</TD>
			<TD WIDTH=346>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>Select
				2C for GLO L2 (default 2P) *</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=83>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-JL1Z</B></FONT></P>
			</TD>
			<TD WIDTH=346>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>Select
				1Z for QZS L1 (default 1C) *</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=83>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-JL1X</B></FONT></P>
			</TD>
			<TD WIDTH=346>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>Select
				1X for QZS L1 (default 1C) *</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=83>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-NOET</B></FONT></P>
			</TD>
			<TD WIDTH=346>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>Discard
				epoch time message ET (::)</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD ROWSPAN=2 WIDTH=113 HEIGHT=4>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0">NVS
				NV08C BINR</P>
			</TD>
			<TD WIDTH=83>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-EPHALL</B></FONT></P>
			</TD>
			<TD WIDTH=346>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>Input
				all of ephemerides</B></FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=83>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>-TADJ=tint</B></FONT></P>
			</TD>
			<TD WIDTH=346>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT FACE="Courier New, serif"><B>Adjust
				time tags to multiples of tint (sec)</B></FONT></P>
			</TD>
		</TR>
	</TBODY>
</TABLE>
<P CLASS="western" ALIGN=CENTER STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
<FONT FACE="Courier New, serif"><B>*</B></FONT> Refer Appendix D.3
for signal IDs, <FONT FACE="Courier New, serif"><B>**</B></FONT>
Refer Appendix D.4 for default signal priority</P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
<BR>
</P>
<H1 CLASS="western" STYLE="page-break-before: always"><A NAME="__RefHeading__24445_755379278"></A><A NAME="_Toc352540086"></A>
Appendix E	Models and Algorithms</H1>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in">This appendix briefly
describes the models and algorithms involved in RTKLIB. The common
acronyms used for models or equations in the appendix are shown as
follows.</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in">		: speed of light
(m/s)</P>
<P CLASS="western" STYLE="margin-bottom: 0in"> 	:  pseudorange
measurement of signal (m)</P>
<P CLASS="western" STYLE="margin-bottom: 0in"> 	:  Doppler frequency
measurement of signal (Hz)</P>
<P CLASS="western" STYLE="margin-bottom: 0in"> 	:  carrier-phase
measurement of signal (cycle)</P>
<P CLASS="western" STYLE="margin-bottom: 0in"> 	:  phase-range
measurement of signal (m)</P>
<P CLASS="western" STYLE="margin-bottom: 0in">		: navigation signal
reception time at receiver (s)</P>
<P CLASS="western" STYLE="margin-bottom: 0in">		: navigation signal
transmission time at satellite (s)</P>
<P CLASS="western" STYLE="margin-bottom: 0in">		: geometric range
between satellite and receiver antennas (m)</P>
<P CLASS="western" STYLE="margin-bottom: 0in">		: range-rate between
satellite and receiver antennas (m/s)</P>
<P CLASS="western" STYLE="margin-bottom: 0in">	: satellite position
at time  in ECEF (m)</P>
<P CLASS="western" STYLE="margin-bottom: 0in">	: satellite velocity
at time  in ECEF (m)</P>
<P CLASS="western" STYLE="margin-bottom: 0in">	: receiver antenna
position at time  in ECEF (m)</P>
<P CLASS="western" STYLE="margin-bottom: 0in">	: receiver antenna
velocity at time  in ECEF (m/s)</P>
<P CLASS="western" STYLE="margin-bottom: 0in">		: LOS vector from
receiver antenna  to satellite in ECEF</P>
<P CLASS="western" STYLE="margin-bottom: 0in">	: LOS vector from
receiver antenna  to satellite in local coordinates</P>
<P CLASS="western" STYLE="margin-bottom: 0in">		: coordinates
rotation matrix from ECEF to local coordinates at receiver antenna
position</P>
<P CLASS="western" STYLE="margin-bottom: 0in">		: coordinates
rotation matrix from ECEF to satellite body-fixed coordinates</P>
<P CLASS="western" STYLE="margin-bottom: 0in">		: latitude of
receiver antenna position (rad)</P>
<P CLASS="western" STYLE="margin-bottom: 0in">		: longitude of
receiver antenna position (rad)</P>
<P CLASS="western" STYLE="margin-bottom: 0in">		: azimuth angle of
satellite direction (rad)</P>
<P CLASS="western" STYLE="margin-bottom: 0in">		: elevation angle of
satellite direction (rad)</P>
<P CLASS="western" STYLE="margin-bottom: 0in">	: receiver clock bias
at time  (s)</P>
<P CLASS="western" STYLE="margin-bottom: 0in">	: receiver clock drift
at time  (s/s)</P>
<P CLASS="western" STYLE="margin-bottom: 0in">	: satellite clock bias
at time  (s)</P>
<P CLASS="western" STYLE="margin-bottom: 0in">	: satellite clock
drift at time  (s/s)</P>
<P CLASS="western" STYLE="margin-bottom: 0in">		: tropospheric delay
(m)</P>
<P CLASS="western" STYLE="margin-bottom: 0in">		:  ionospheric delay
(m)</P>
<P CLASS="western" STYLE="margin-bottom: 0in"> 		:  carrier frequency
(Hz)</P>
<P CLASS="western" STYLE="margin-bottom: 0in"> 		:  carrier wave
length (m)</P>
<P CLASS="western" STYLE="margin-bottom: 0in"> 	:  carrier-phase bias
(cycle)</P>
<P CLASS="western" STYLE="margin-bottom: 0in"> 	:  carrier-phase
integer ambiguity (cycle)</P>
<P CLASS="western" STYLE="margin-bottom: 0in">		: measurement errors
of pseudorange (m)</P>
<P CLASS="western" STYLE="margin-bottom: 0in">		: measurement errors
of carrier-phase (cycle)</P>
<P CLASS="western" STYLE="margin-bottom: 0in">		: measurement errors
of phase-range (m)</P>
<P CLASS="western" STYLE="margin-bottom: 0in">		: earth rotation
angle velocity (rad/s)</P>
<P CLASS="western" STYLE="margin-bottom: 0in">	:  receiver antenna
phase center offset in local coordinates (m)</P>
<P CLASS="western" STYLE="margin-bottom: 0in">	:  satellite antenna
phase center offset in satellite body-fixed coordinates (m)</P>
<P CLASS="western" STYLE="margin-bottom: 0in"> :  receiver antenna
phase center variation (m)</P>
<P CLASS="western" STYLE="margin-bottom: 0in">	:  satellite antenna
phase center variation (m)</P>
<P CLASS="western" STYLE="margin-bottom: 0in">		: off-nadir angle of
receiver antenna direction from satellite (rad)</P>
<P CLASS="western" STYLE="margin-bottom: 0in">	: displacement by
earth tides at receiver position in local coordinates (m)</P>
<P CLASS="western" STYLE="margin-bottom: 0in">		: phase windup effect
(cycle)</P>
<P CLASS="western" STYLE="margin-bottom: 0in">	: relativity
correction for satellite clock (s)</P>
<P CLASS="western" STYLE="margin-bottom: 0in">	: ECI to ECEF
coordinates transformation matrix at time 
</P>
<P CLASS="western" STYLE="margin-bottom: 0in">	: coordinates rotation
matrix around x-axis by angle 
</P>
<P CLASS="western" STYLE="margin-bottom: 0in">	: coordinates rotation
matrix around y-axis by angle 
</P>
<P CLASS="western" STYLE="margin-bottom: 0in">	: coordinates rotation
matrix around z-axis by angle 
</P>
<P CLASS="western" STYLE="margin-bottom: 0in">	: SD
(single-difference) between satellite  and 
</P>
<P CLASS="western" STYLE="margin-bottom: 0in">		: SD
(single-difference) between receiver  and 
</P>
<P CLASS="western" STYLE="margin-bottom: 0in">	: tropospheric zenith
total delay (m)</P>
<P CLASS="western" STYLE="margin-bottom: 0in">	: tropospheric zenith
hydrostatic delay (m)</P>
<P CLASS="western" STYLE="margin-bottom: 0in">	: east component of
tropospheric gradient</P>
<P CLASS="western" STYLE="margin-bottom: 0in">	: north component of
tropospheric gradient</P>
<P CLASS="western" STYLE="margin-bottom: 0in">	: mapping function for
hydrostatic tropospheric delay</P>
<P CLASS="western" STYLE="margin-bottom: 0in">	: mapping function for
wet tropospheric delay</P>
<P CLASS="western" STYLE="margin-bottom: 0in">		: mapping function
for ionospheric delay</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
<BR>
</P>
<H2 CLASS="western" STYLE="page-break-before: always"><A NAME="__RefHeading__24447_755379278"></A><A NAME="_Toc352540087"></A>
E.1	Time System</H2>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in">RTKLIB internally uses GPST (GPS Time)
for GNSS data handling and positioning algorithms. The time of input
data expressed in other time systems like UTC  (Universal Time
Coordinated) is converted to GPST before internal processing or the
GPST of the internal data is converted to the appropriate other time
system before output. One of the reasons why using GPST is to avoid
leap seconds handling. UTC, which is the most generally used time
system, is not a continuous time system with a second jump by the
leap second insertion or deletion.</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in">The GPST is often expressed as a GPS
week number and TOW (time of week) in seconds since the start epoch
of 00:00:00 UTC on January 6, 1980. RTKLIB, however, does not use
such a convention. In GNSS data processing, we often need to convert
a time to a range or a range to a time. The TOW even expressed as a
double precision has only the resolution of  s in time, which is
equivalent to the resolution of 0.04 m in range. So, instead, RTKLIB
expresses time as the type <FONT FACE="Consolas, serif"><B>gtime_t</B></FONT>
defined as:</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.13in; margin-bottom: 0in; line-height: 150%">
<FONT FACE="Courier New, serif"><B>typedef struct {</B></FONT></P>
<P STYLE="margin-left: 0.13in; margin-bottom: 0in; line-height: 150%">
    <FONT FACE="Courier New, serif"><B>time_t time; /* time (s)
expressed by standard time_t */</B></FONT></P>
<P STYLE="margin-left: 0.13in; margin-bottom: 0in; line-height: 150%">
    <FONT FACE="Courier New, serif"><B>double sec;  /* fraction of
second under 1 s */</B></FONT></P>
<P STYLE="margin-left: 0.13in; margin-bottom: 0in; line-height: 150%">
<FONT FACE="Courier New, serif"><B>} gtime_t;</B></FONT></P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in">where the <FONT FACE="Courier New, serif"><B>time_t</B></FONT>
is the standard time type provided by the standard C library. The
internal representation of the <FONT FACE="Courier New, serif"><B>time_t
</B></FONT>depends upon the computer system. It is often implemented
by an unsigned 32 bit integer as the number of total seconds since
00:00:00 on January 1, 1970. Due to the bit length limitation the
integer, the <FONT FACE="Courier New, serif"><B>gtime_t</B></FONT>
cannot handle the time before January 1, 1970 or after January 19,
2038 in this case.</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in">The <FONT FACE="Courier New, serif"><B>sec</B></FONT>
of the <FONT FACE="Courier New, serif"><B>gtime_t</B></FONT> holds
the fractional second. The <FONT FACE="Courier New, serif"><B>sec</B></FONT>
has the resolution of  m in range adequate for GNSS precise position
computation. RTKLIB also provides several useful APIs to handle the
<FONT FACE="Courier New, serif"><B>gtime_t</B></FONT> including
adding, difference, conversion to/from the GPS week number and TOW.</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<OL>
	<LI><P STYLE="margin-bottom: 0in">	GPST and UTC (Universal Time
	Coordinated)</P>
</OL>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">The rough
conversion of GPST to UTC (Universal Time Coordinated) or UTC to GPST
can be expressed simply as:</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in">							(E.1.1)</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in">							(E.1.2)</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">where  and  are
the time expressed in UTC (s) and the time in GPST (s).  is the delta
time (s) between UTC and GPST due to the cumulative leap seconds
since January 6, 1980. The values of  are shown in Table E.1-1 until
March 2013.</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in">Table E.1-1    GPST-UTC
Values (until March 2013)</P>
<P STYLE="margin-left: 1.63in; margin-bottom: 0in">          Time
Since (in UTC)                  (s)</P>
<P STYLE="margin-left: 1.62in; margin-bottom: 0in">  
<FONT FACE="Courier New, serif"><B>-----------------------------</B></FONT></P>
<P STYLE="margin-left: 1.62in; margin-bottom: 0in">    <FONT FACE="Courier New, serif"><B>1980-01-06
00:00:00      0</B></FONT></P>
<P STYLE="margin-left: 1.62in; margin-bottom: 0in">    <FONT FACE="Courier New, serif"><B>1981-07-01
00:00:00      1</B></FONT></P>
<P STYLE="margin-left: 1.62in; margin-bottom: 0in">    <FONT FACE="Courier New, serif"><B>1982-07-01
00:00:00      2</B></FONT></P>
<P STYLE="margin-left: 1.62in; margin-bottom: 0in">    <FONT FACE="Courier New, serif"><B>1983-07-01
00:00:00      3</B></FONT></P>
<P STYLE="margin-left: 1.62in; margin-bottom: 0in">    <FONT FACE="Courier New, serif"><B>1987-01-01
00:00:00      4</B></FONT></P>
<P STYLE="margin-left: 1.62in; margin-bottom: 0in">    <FONT FACE="Courier New, serif"><B>1988-01-01
00:00:00      5</B></FONT></P>
<P STYLE="margin-left: 1.62in; margin-bottom: 0in">    <FONT FACE="Courier New, serif"><B>1990-01-01
00:00:00      6</B></FONT></P>
<P STYLE="margin-left: 1.62in; margin-bottom: 0in">    <FONT FACE="Courier New, serif"><B>1991-01-01
00:00:00      7</B></FONT></P>
<P STYLE="margin-left: 1.62in; margin-bottom: 0in">    <FONT FACE="Courier New, serif"><B>1992-07-01
00:00:00      8</B></FONT></P>
<P STYLE="margin-left: 1.62in; margin-bottom: 0in">    <FONT FACE="Courier New, serif"><B>1993-07-01
00:00:00      9</B></FONT></P>
<P STYLE="margin-left: 1.62in; margin-bottom: 0in">    <FONT FACE="Courier New, serif"><B>1994-07-01
00:00:00     10</B></FONT></P>
<P STYLE="margin-left: 1.62in; margin-bottom: 0in">    <FONT FACE="Courier New, serif"><B>1996-01-01
00:00:00     11</B></FONT></P>
<P STYLE="margin-left: 1.62in; margin-bottom: 0in">    <FONT FACE="Courier New, serif"><B>1999-01-01
00:00:00     13</B></FONT></P>
<P STYLE="margin-left: 1.62in; margin-bottom: 0in">    <FONT FACE="Courier New, serif"><B>1997-07-01
00:00:00     12</B></FONT></P>
<P STYLE="margin-left: 1.62in; margin-bottom: 0in">    <FONT FACE="Courier New, serif"><B>2006-01-01
00:00:00     14</B></FONT></P>
<P STYLE="margin-left: 1.62in; margin-bottom: 0in">    <FONT FACE="Courier New, serif"><B>2009-01-01
00:00:00     15</B></FONT></P>
<P STYLE="margin-left: 1.62in; margin-bottom: 0in">    <FONT FACE="Courier New, serif"><B>2012-07-01
00:00:00     16</B></FONT></P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">The accuracy of
the approximation in (E.1.1) or (E.1.2) is within several 10 ns. By
using the UTC parameters in GPS navigation messages,  we can convert
GPST to UTC or UTC to GPST more accurately as:</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in">				(E.1.3)</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">where , , ,, are  
are the UTC parameters provided in GPS navigation messages. More
strictly, UTC in (E.1.3) is UTC(USNO), which is the US local
implementation of UTC. The difference between UTC and UTC(USNO) can
be obtained in Circular T provided by BIPM <SUP>[72]</SUP>. The
difference is usually several ns level.</P>
<P STYLE="margin-left: 1in; margin-bottom: 0in"><BR>
</P>
<OL START=2>
	<LI><P STYLE="margin-bottom: 0in">	GLONASST (GLONASS Time)</P>
</OL>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">GLONASST (GLONASS
Time) is based on UTC(SU) and includes leap second insertion or
deletion. GLONASST is also aligned to the local time. So, roughly,
the time  (s) in GLONASST can be converted to the time  (s) in UTC.</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in">							(E.1.4)</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">More accurately,
the UTC parameters for GLONASST in GLONASS navigation message should
be used similar to the GPST and UTC conversion. Ignoring the leap
seconds and the 3 hour offset, the difference between GPST and
GLONASST is usually 100 or several 100 ns level.</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<OL START=3>
	<LI><P STYLE="margin-bottom: 0in">GST (Galileo System Time)</P>
</OL>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">GST (Galileo
System Time) is composed of week number from the origin of the
Galileo time and the TOW (time of week) in seconds. The GST start
epoch is 00:00:00 UTC on August 22, 1999. At the start epoch, GST
shall be ahead of UTC by 13 seconds. The GST is continuous time
without leap second insertion or deletion. So, the GST is aligned to
GPST except for the 1024 weeks difference of the time system origin
and a small time offset (GGTO). Note that the Galileo week number is
provided as equal to the GPS week number in the RINEX convention.</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<OL START=4>
	<LI><P STYLE="margin-bottom: 0in">QZSST (QZSS Time)</P>
</OL>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">QZSST (QZSS Time)
is aligned to GPST. It has the same origin as GPST and the same
definition of one-second of GPST. Practically, QZSST can be handled
as same as GPST.</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<OL START=5>
	<LI><P STYLE="margin-bottom: 0in">BDT (BeiDou Navigation Satellite
	System Time)</P>
</OL>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">BDT (BeiDou
Navigation Satellite System Time) is a continuous time system without
leap second insertion or deletion. The start epoch of BDT is 00:00:00
UTC on January 1, 2006. The offset of BDT with respect to UTC is
controlled within 100 ns (modulo 1 second). So, the time  (s) in GPST
can roughly be converted to the time  (s) in BDT within the accuracy
of 200 ns as:</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in">							(E.1.5)</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">More accurately,
the UTC parameters for BDT in BeiDou navigation messages should be
used similar to the GPST and UTC conversion.</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
<BR>
</P>
<H2 CLASS="western" STYLE="page-break-before: always"><A NAME="__RefHeading__24449_755379278"></A><A NAME="_Toc352540088"></A>
E.2	Coordinates System</H2>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in">The receiver or satellite positions in
RTKLIB are internally represented as the X, Y, Z components in an
ECEF (earth center earth fixed) coordinates system. What ECEF frame
used is not explicitly defined but depends on the satellite ephemeris
and the predefined base station position. For example, with GPS
signals and navigation data, the single point positioning results are
obtained in WGS84. The baseline analysis with the base station with
the position in an ECEF frame basically brings the rover position in
the same ECEF frame. Practically, all of usually used ECEF frames in
GNSS navigation processing like WGS 84, PZ90.02 and ITRF, are
identical within the accuracy of broadcast ephemeris or single point
positioning. However, more strict and careful handling of the
coordinates system is needed for the baseline analysis or PPP. The
unified coordinates system is desirable to minimize the processing
error in these cases.</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<OL>
	<LI><P STYLE="margin-bottom: 0in">	Transformation from geodetic
	position to ECEF XYZ position</P>
</OL>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">The geodetic
position are defined based on a reference ellipsoid shown in Figure
E.2-1. The geodetic latitude , longitude  and the ellipsoidal height 
can be transformed to the ECEF XYZ position  as follows:</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in">								(E.2.1)</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in">							(E.2.2)</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in">							(E.2.3)</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">where:</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in">	: major radius of
the earth reference ellipsoid (m)</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in">	: flattening of
the earth reference ellipsoid</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">Current version
RTKLIB always uses the following values for  and  of the reference
ellipsoid provided by the WGS84 datum.</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in">(m)</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in">Figure E.2-1  Reference
Ellipsoid</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<OL START=2>
	<LI><P STYLE="margin-bottom: 0in">Transformation from ECEF XYZ
	position to geodetic position</P>
</OL>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">To transform the
XYZ position  in ECEF to the geodetic position, the following
procedure is applied. The geodetic latitude is derived by an
iterative method in the procedure.</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">								(E.2.4)</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">								(E.2.5)</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">					(E.2.6)</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">								(E.2.7)</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">								(E.2.8)</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">							(E.2.9)</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<OL START=3>
	<LI><P STYLE="margin-bottom: 0in">Transformation between local
	coordinates and ECEF</P>
</OL>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">The local
coordinates at the receiver position, which is also called as ENU
coordinates, is often used in GNSS navigation processing.  The
rotation matrix of the ECEF coordinates to the local coordinates are
expressed as:</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">					(E.2.10)</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">where  and  are
the geodetic latitude and the longitude of the receiver position. By
using the and the receiver position  in the ECEF coordinates, the
position  in the ECEF coordinates can be transformed to the position 
in the local coordinates as:</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in">							(E.2.11)</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<OL START=4>
	<LI><P STYLE="margin-bottom: 0in">	Geoid models</P>
</OL>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">To obtain the
geodetic height derived from the ellipsoidal height, we should
consider the geoid height. The geodetic height  (m)  is expressed as:</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in">							(E.2.12)</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">where  is the
geoid height (m) at the latitude  and the longitude . RTKLIB supports
the following geoid models selectable by the processing option &quot;Geoid
Model&quot;. All of these geoid models are provided as the geoid
heights at the latitude and longitude grid points. RTKLIB uses
bi-linear interpolation to obtain the value for an appropriate
latitude and longitude position. To use these geoid model except for
the internal model, the geoid model data file should be downloaded
and the file path should be set as the processing option &quot;Geoid
Data File&quot;. 
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">(a) Internal	: 1
deg x 1 deg grid geoid derived from EGM96</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">(b) EGM96	: 15&quot;
x 15&quot; grid EGM96 geoid model</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">(c) EGM2008	: 2.5&quot;
x 2.5&quot; grid or 1&quot; x 1&quot; grid EGM2008 geoid model</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">(d) GSI 2000	: 1&quot;
x 1.5&quot; grid GSI 2000 geoid model (only surrounding of Japanese
island)</P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
<BR>
</P>
<H2 CLASS="western" STYLE="page-break-before: always"><A NAME="__RefHeading__24451_755379278"></A><A NAME="_Toc352540089"></A>
E.3	GNSS Signal Measurement Models</H2>
<P ALIGN=LEFT STYLE="margin-left: 0.25in; margin-bottom: 0in; widows: 2; orphans: 2">
<BR>
</P>
<OL>
	<LI><P ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">GNSS
	Signal Structure</P>
</OL>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in; widows: 2; orphans: 2">
Figure E.3-1 shows a typical GNSS signal structure. The GNSS signal
is generally composed of multiplication of the carrier frequency
(Carrier), the spreading code (Code) and the navigation data (Data).
The spreading codes are also called as PRN (pseudo random noise)
codes. The detailed specifications of these GNSS signals provided by
GPS, GLONASS, Galileo, QZSS, BeiDou and SBAS are found in Appendix F.</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in; widows: 2; orphans: 2">
<BR>
</P>
<P ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2"><BR>
</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in; widows: 2; orphans: 2">Figure
E.3-1   GNSS Signal Structure</P>
<P ALIGN=LEFT STYLE="margin-left: 0.25in; margin-bottom: 0in; widows: 2; orphans: 2">
<BR>
</P>
<P ALIGN=LEFT STYLE="margin-left: 0.25in; margin-bottom: 0in; widows: 2; orphans: 2">
<BR>
</P>
<OL START=2>
	<LI><P ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">Pseudorange
	measurement model</P>
</OL>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in; widows: 2; orphans: 2">
The pseudorange is defined as &quot;the distance from the receiver
antenna to the satellite antenna including receiver and satellite
clock offsets (and other biases, such as atmospheric delays)&quot;
<SUP>[9]</SUP>.  The  pseudorange can be expressed by using the
signal reception time   (s) measured by the receiver clock  and the
signal transmission time  (s) measured by the satellite clock  as:</P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-left: 0.25in; margin-bottom: 0in; widows: 2; orphans: 2">
<BR>
</P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-left: 0.38in; margin-bottom: 0in; widows: 2; orphans: 2">
								(E.3.1)</P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-left: 0.25in; margin-bottom: 0in; widows: 2; orphans: 2">
<BR>
</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in; widows: 2; orphans: 2">
The equation can be written by using the geometric range  between
satellite and receiver antennas, the receiver and satellite clock
biases , the ionospheric and tropospheric delay ,  and the
measurement error  as: <SUP>[64]</SUP></P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-left: 0.38in; margin-bottom: 0in; widows: 2; orphans: 2">
<BR>
</P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-left: 0.38in; margin-bottom: 0in; widows: 2; orphans: 2">
					(E.3.2)</P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
<BR>
</P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
<BR>
</P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
<BR>
</P>
<P CLASS="western" ALIGN=CENTER STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
Figure E.3-2   Pseudorange Model</P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-left: 0.25in; margin-bottom: 0in; widows: 2; orphans: 2">
<BR>
</P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-left: 0.25in; margin-bottom: 0in; widows: 2; orphans: 2">
<BR>
</P>
<OL START=3>
	<LI><P ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">Carrier-phase
	and phase-range measurement model</P>
</OL>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in; widows: 2; orphans: 2">
The carrier-phase is &quot;... actually being a measurement on the
beat frequency between the received carrier of the satellite signal
and a receiver-generated reference frequency&quot; <SUP>[9]</SUP>.
The    carrier-phase   can be expressed as:</P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-left: 0.25in; margin-bottom: 0in; widows: 2; orphans: 2">
<BR>
</P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-left: 0.38in; margin-bottom: 0in; widows: 2; orphans: 2">
			(E.3.3)</P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-left: 0.25in; margin-bottom: 0in; widows: 2; orphans: 2">
<BR>
</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in; widows: 2; orphans: 2">
where  is the  initial time (s),  is the  phase  (cycle) of receiver
local oscillator and is the  phase (cycle) of transmitted navigation
signal at the time .  is the  initial phase (cycle) of receiver local
oscillator and  is the  initial phase (cycle) of transmitted
navigation signal at the time .</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in; widows: 2; orphans: 2">
<BR>
</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in; widows: 2; orphans: 2">
The   phase-range , defined as the carrier-phase multiplied by the
carrier frequency  in m, also can be expressed by using the carrier
phase bias  and carrier-phase correction terms  including antenna
phase center offsets and variations, station displacement by earth
tides, phase windup effect and relativity correction on the satellite
clock as:</P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-left: 0.25in; margin-bottom: 0in; widows: 2; orphans: 2">
<BR>
</P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-left: 0.38in; margin-bottom: 0in; widows: 2; orphans: 2">
			(E.3.4)</P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-left: 0.25in; margin-bottom: 0in; widows: 2; orphans: 2">
<BR>
</P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-left: 0.25in; margin-bottom: 0in; widows: 2; orphans: 2">
where:</P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-left: 0.38in; margin-bottom: 0in; widows: 2; orphans: 2">
							(E.3.5)</P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-left: 0.38in; margin-bottom: 0in; widows: 2; orphans: 2">
	(E.3.6)</P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-left: 0.25in; margin-bottom: 0in; widows: 2; orphans: 2">
<BR>
</P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-left: 0.25in; margin-bottom: 0in; widows: 2; orphans: 2">
 is often called as carrier-phase integer ambiguity, carrier-cycle
ambiguity or simply ambiguity. For the detailed formulation of the
carrier-phase correction terms, refer Appendix E.9.</P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-left: 0.25in; margin-bottom: 0in; widows: 2; orphans: 2">
<BR>
</P>
<OL START=4>
	<LI><P ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">Geometric
	range between receiver and satellite antennas</P>
</OL>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in; widows: 2; orphans: 2">
The geometric range is defined as the physical distance between the
satellite antenna phase center position and the receiver antenna
phase center position in the inertial coordinates. At first, the
signal transmission time   can be derived from:</P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-left: 0.25in; margin-bottom: 0in; widows: 2; orphans: 2">
<BR>
</P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-left: 0.38in; margin-bottom: 0in; widows: 2; orphans: 2">
							(E.3.7)</P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-left: 0.25in; margin-bottom: 0in; widows: 2; orphans: 2">
<BR>
</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in; widows: 2; orphans: 2">
The both sides in the equation includes . So several iterations are
needed to solve the equation.  The geometric range can be expressed
by using the receiver and satellite antenna phase center positions 
at the time  and  at the time  in the ECEF (earth center earth fixed)
coordinates as:</P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-left: 0.25in; margin-bottom: 0in; widows: 2; orphans: 2">
<BR>
</P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-left: 0.38in; margin-bottom: 0in; widows: 2; orphans: 2">
						(E.3.8)</P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-left: 0.25in; margin-bottom: 0in; widows: 2; orphans: 2">
<BR>
</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in; widows: 2; orphans: 2">
where  is the ECEF to ECI (earth center inertial) coordinates
transformation matrix at the time . For the expression in the ECEF
coordinates, the earth rotation effect has to be incorporated in to
obtain the geometric range. The equation can be approximated by one
of the following equations with adequate precision under 1 mm level.
Current version RTKLIB always uses the equation (F.3.8b) for the
geometric range. The last term in (F.3.8b) is sometimes called as
Sagnac effect.</P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-left: 0.25in; margin-bottom: 0in; widows: 2; orphans: 2">
<BR>
</P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-left: 0.38in; margin-bottom: 0in; widows: 2; orphans: 2">
						(E.3.8a)</P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-left: 0.38in; margin-bottom: 0in; widows: 2; orphans: 2">
 					(E.3.8b)</P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-left: 0.38in; margin-bottom: 0in; widows: 2; orphans: 2">
						(E.3.8c)</P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-left: 0.38in; margin-bottom: 0in; widows: 2; orphans: 2">
<BR>
</P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-left: 0.38in; margin-bottom: 0in; widows: 2; orphans: 2">
<BR>
</P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
<BR>
</P>
<P CLASS="western" ALIGN=CENTER STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
Figure E.3-1 Geometric Range and Earth Rotation Correction</P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
<BR>
</P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
<BR>
</P>
<OL START=5>
	<LI><P ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">Azimuth
	and elevation angles of satellite direction</P>
</OL>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in; widows: 2; orphans: 2">
The unit LOS (line-of-sight) vector from the receiver to the
satellite can be expressed in the ECEF coordinates as:</P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-left: 0.25in; margin-bottom: 0in; widows: 2; orphans: 2">
<BR>
</P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-left: 0.38in; margin-bottom: 0in; widows: 2; orphans: 2">
							(E.3.9)</P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-left: 0.25in; margin-bottom: 0in; widows: 2; orphans: 2">
<BR>
</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in; widows: 2; orphans: 2">
In the equation, the earth rotation effect is neglected. The azimuth
and elevation angles  and  of the satellite direction from the
receiver site can be derived from:</P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-left: 0.25in; margin-bottom: 0in; widows: 2; orphans: 2">
<BR>
</P>
<P ALIGN=LEFT STYLE="margin-left: 0.38in; margin-bottom: 0in">						(E.3.10)</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in">							(E.3.11)</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in">							(E.3.12)</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">where  is the
coordinates rotation matrix from ECEF to the local coordinates at the
receiver position. Refer E.2 for detailed formation of the matrix.</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in">Figure E.3-2   Local
Coordinates and Azimuth and Elevation Angles</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
<BR>
</P>
<H2 CLASS="western" STYLE="page-break-before: always"><A NAME="__RefHeading__24453_755379278"></A><A NAME="_Toc352540090"></A>
E.4	GNSS Satellite Ephemerides and Clocks</H2>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT COLOR="#000000">RTKLIB
supports broadcast ephemerides and clocks for GPS, GLONASS, Galileo,
QZSS, BeiDou and SBAS. It also supports the precise ephemerides and
clocks provided as the SP3-c </FONT><FONT COLOR="#000000"><SUP>[22]</SUP></FONT><FONT COLOR="#000000">
and clock RINEX </FONT><FONT COLOR="#000000"><SUP>[15]</SUP></FONT><FONT COLOR="#000000">
including Galileo, QZSS and BeiDou for post processing modes. For
real-time modes, the broadcast ephemerides and clocks corrected by
the SBAS long-term and fast corrections and the RTCM 3 SSR (state
space representation) corrections are also supported. The following
equations show the ephemeris and clock models used in RTKLIB.</FONT></P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<OL>
	<LI><P STYLE="margin-bottom: 0in">	Broadcast ephemerides and clocks
	for GPS, Galileo and QZSS <SUP>[1] [5] [6]</SUP></P>
</OL>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">Broadcast
ephemeris and SV clock parameters for GPS, Galileo and QZSS are given
in navigation messages as:</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in">	(E.4.1)</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in">By
using these parameters, the satellite position (antenna phase center
position)  in ECEF, the satellite clock bias  and clock drift  are
computed as:</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in">								(E.4.2)</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in">							(E.4.3)</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in">							(E.4.4)</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in">							(E.4.5)</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in">							(E.4.6)</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in">						(E.4.7)</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in">						(E.4.8)</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in">							(E.4.9)</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in">								(E.4.10)</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in">							(F.4.11)</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in">							(E.4.12)</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in">						(E.4.13)</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in">					(E.4.14)</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in">								(E.4.15)</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in">				(E.4.16)</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in">							(E.4.17)</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in">where:</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in">	:
earth gravitational constant (m<SUP>3</SUP>/s<SUP>2</SUP>for GPS and
QZSS, m<SUP>3</SUP>/s<SUP>2</SUP></P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in"><SUP>	
 </SUP>for Galileo)</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in">	:
earth angular velocity (rad/s)</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in">
for  pseudorange</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in"> :
group delay parameters for GPS and QZSS,  for Galileo (s)</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in">The
Kepler equation (E.4.4) can be solved the following iteration by
Newton's method.</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in">								(E.4.18)</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in">						(E.4.19)</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in">								(E.4.20)</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in">The
broadcast ephemerides and clock are applied in case that the
processing option &quot;Satellite Ephemeris/Clock&quot; to
&quot;Broadcast&quot; as well as GLONASS, BeiDou and SBAS.</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<OL START=2>
	<LI><P STYLE="margin-bottom: 0in">	Broadcast ephemerides and clocks
	for GLONASS <SUP>[4]</SUP></P>
</OL>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">Broadcast
ephemeris and clock parameters for GLONASS are given in the
navigation messages as:</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in">					(E.4.21)</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">The differential
equations for the satellite position and velocity in ECEF (PZ90.02)
can be formed as:</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in">, , 						(E.4.22)</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in">				(E.4.23)</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in">				(E.4.24)</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in">					(E.4.25)</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">where:</P>
<P STYLE="margin-left: 0.37in; margin-bottom: 0in">	: earth
semi-major axis (m)</P>
<P STYLE="margin-left: 0.37in; margin-bottom: 0in">	: earth
gravitational constant (m<SUP>3</SUP>/s<SUP>2</SUP>)</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in">	:
earth angular velocity (rad/s)</P>
<P STYLE="margin-left: 0.37in; margin-bottom: 0in">	: second zonal
harmonic of the geopotential ()</P>
<P STYLE="margin-left: 0.37in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">Note that two
errata in A.3.1.2 of GLONASS ICD 5.1 <SUP>[4]</SUP> has be corrected
in the models above.</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">The satellite
position  and velocity  at the time  can be derived by the RK4
(Runge-Kutta 4th order and stage) numerical integration to solve
these differential equations with the initial satellite position  and
velocity at the reference time . For satellite clock bias  and drift 
 at the epoch time  are also derived as:</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in">							(E.4.26)</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in">								(E.4.27)</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">The relativistic
effect in the satellite clock are included in the GLONASS clock
parameters. So the relativistic correction is not applied in this
case.</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<OL START=3>
	<LI><P STYLE="margin-bottom: 0in">	Broadcast ephemerides and clocks
	for BeiDou <SUP>[7]</SUP></P>
</OL>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">For BeiDou
satellites, the similar ephemeris and clock parameters as GPS,
Galileo and QZSS are provided in the navigation messages as:</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in">	(E.4.28)</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">For MEO and IGSO
satellites of BeiDou, the same formulations as (1) for GPS ephemeris
and clock, except for =, =rad/s and the time  is expressed in BDT.</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">To obtain the
satellite position  of BeiDou GEO satellites at the time  in BDT, the
equation (E.5.13) and (E.5.14) should be replaced by:</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in">							(F.4.29)</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in">				(E.4.30)</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">where:</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in">, 
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<OL START=4>
	<LI><P STYLE="margin-bottom: 0in">	Broadcast ephemerides and clocks
	for SBAS <SUP>[8]</SUP></P>
</OL>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">Navigation message
parameters for SBAS GEO satellites are given in the SBAS messages
(message type 9) as:</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in">					(E.4.31)</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">By using these
parameters, the satellite position  in ECEF and satellite clock bias 
are computed as:</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in">					(E.4.32)</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in">						(E.4.33)</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<OL START=5>
	<LI><P STYLE="margin-bottom: 0in">	SBAS orbit and clock corrections
	<SUP>[8]</SUP></P>
</OL>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">The SBAS orbit and
clock corrections are defined as the following parameters.</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in">					(E.4.38)</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">The  indicates the
target broadcast ephemeris and clock parameters. The corrected
satellite position  at time  is computed as:</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in">					(E.4.39)</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">where:</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in">	: satellite
position at time  computed by the broadcast ephemeris with  (m)</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">The corrected
satellite clock bias  at the time  is also computed with the SSR
correction as:</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in">					(E.4.40)</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">where:</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in">	: satellite clock
bias at time  computed by the broadcast clock with .</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in">The
SBAS correction with broadcast ephemerides and clocks are applied in
case that the processing option &quot;Satellite Ephemeris/Clock&quot;
to &quot;Broadcast+SBAS&quot;.</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<OL START=6>
	<LI><P STYLE="margin-bottom: 0in">	Precise ephemerides and clocks</P>
</OL>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">The precise
ephemerides for GPS, GLONASS, Galileo, QZSS and BeiDou are usually
provided as SP3-c files containing satellite positions and velocities
(optional) at every 15 min or 5 min epochs. To obtain the satellite
position at the time , an appropriate interpolation is needed. RTKLIB
uses the fixed degree () polynomial interpolation by Newton-Neville's
algorithm as:</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in">							(E.4.34)</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in">				(E.4.35)</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">where  is the
degree of the polynomial for the interpolation and  are the ephemeris
values for each components at the epochs . For example, in the  case,
the interpolated value  at the time  can be derived as:</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in">		</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in">	</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in">				</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in">			</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in">				</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in">	</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in">		</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">Note that precise
ephemerides usually present the CoM (center of mass) positions of
satellite not as the antenna phase center position. So users should
correct the satellite antenna phase center offset to use the precise
ephemerides. For details, refer Appendix E.8.</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">In spite of the
precise ephemeris high-order polynomial interpolation, a simple
linear interpolation is implemented for precise clocks provided as
SP3-c or clock RINEX files as:</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in">				(E.4.36)</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">For the precise
clocks provided by IGS (International GNSS service), the relativistic
effect should be corrected as: <SUP>[68]</SUP></P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in">				(E.4.37)</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">where  and  are
the satellite position and velocity derived from the precise
ephemerides.</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in">The
precise ephemerides and clocks are applied in case that the
processing option &quot;Satellite Ephemeris/Clock&quot; to &quot;Precise&quot;.</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<OL START=7>
	<LI><P STYLE="margin-bottom: 0in">	RTCM SSR orbit and clock
	corrections <SUP>[18]</SUP></P>
</OL>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">The RTCM SSR orbit
and clock corrections are defined as the following parameters.</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in">		(E.4.41)</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">The  indicates the
target broadcast ephemeris and clock parameters. The corrected
satellite position  at time  is computed as:</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in">							(E.4.42)</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in">						(E.4.43)</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in">							(E.4.44)</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in">						(E.4.43)</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in">					(E.4.45)</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">where:</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in">	: satellite
position at time  computed by the broadcast ephemeris with  (m)</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in">	: satellite
velocity at time  computed by the broadcast ephemeris with  (m/s)</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">The satellite
velocity is computed by the following differential approximation with
 (s).</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in">					(E.4.46)</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">The corrected
satellite clock bias  at the time  is also computed with the SSR
correction as:</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in">						(E.4.47)</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in">						(E.4.48)</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">where:</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in">	: satellite clock
bias at time  computed by the broadcast clock with  with the</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">		  following
relativity correction.</P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-left: 0.38in; margin-bottom: 0in; widows: 2; orphans: 2">
						(E.4.49)</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in">The
SSR corrections with broadcast ephemerides and clocks are applied in
case that the processing option &quot;Satellite Ephemeris/Clock&quot;
to &quot;Broadcast+SSR APC&quot; or &quot;Broadcast+SSR CoM&quot;.</P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-left: 0.38in; margin-bottom: 0in; widows: 2; orphans: 2">
<BR>
</P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
<BR>
</P>
<H2 CLASS="western" STYLE="page-break-before: always"><A NAME="__RefHeading__24455_755379278"></A><A NAME="_Toc352540091"></A>
E.5	Troposphere and Ionosphere Models</H2>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><FONT COLOR="#000000">RTKLIB supports
the following troposphere and ionosphere models.</FONT></P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<OL>
	<LI><P STYLE="margin-bottom: 0in"><FONT COLOR="#000000">	Troposphere
	model</FONT></P>
</OL>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in"><FONT COLOR="#000000">The
standard atmosphere can be expressed as:</FONT></P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in"><FONT COLOR="#000000">					(E.5.1)</FONT></P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in"><FONT COLOR="#000000">						(E.5.2)</FONT></P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in"><FONT COLOR="#000000">					(E.5.3)</FONT></P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in"><FONT COLOR="#000000">where
 is the total pressure (hPa),  is the absolute temperature (K) of the
air,  is the geodetic height above MSL (mean sea level),  is the
partial pressure (hPa) of water vapor and  is the relative humidity. 
The tropospheric delay is expressed by the Saastamoinen model with , 
and  derived from the standard atmosphere.</FONT></P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in"><FONT COLOR="#000000">					(E.5.4)</FONT></P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in"><FONT COLOR="#000000">where
 is the zenith angle (rad) as .</FONT></P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in"><FONT COLOR="#000000">The
standard atmosphere and the Saastamoinen model are applied in case
that the processing option &quot;Troposphere Correction&quot; is set
to &quot;Saastamoinen&quot;, where the geodetic height is
approximated by the ellipsoidal height and the relative humidity is
fixed to 70 %.</FONT></P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<OL START=2>
	<LI><P STYLE="margin-bottom: 0in"><FONT COLOR="#000000">	SBAS
	troposphere model</FONT></P>
</OL>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><FONT COLOR="#000000">If
the processing option &quot;Troposphere correction&quot; is set to
&quot;SBAS&quot;, the SBAS troposphere models defined in the SBAS
receiver specifications are applied. The model often called as &quot;MOPS
model&quot;. Refer [8] A.4.2.4 for details.</FONT></P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<OL START=3>
	<LI><P STYLE="margin-bottom: 0in"><FONT COLOR="#000000">Precise
	troposphere model</FONT></P>
</OL>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in"><FONT COLOR="#000000">If
the processing option &quot;Troposphere Correction&quot; is set to
&quot;Estimate ZTD&quot; or &quot;Estimate ZTD+Grad&quot;, a more
precise troposphere model is applied with strict mapping functions
as:</FONT></P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in">				(E.5.5)</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in">					(E.5.6)</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in"><FONT COLOR="#000000">where:</FONT></P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in"><FONT COLOR="#000000">	:
tropospheric zenith total delay (m)</FONT></P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in"><FONT COLOR="#000000">	:
tropospheric zenith hydro-static delay (m)</FONT></P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in"><FONT COLOR="#000000">	:
hydro-static mapping function</FONT></P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in"><FONT COLOR="#000000">	:
wet mapping function</FONT></P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in"><FONT COLOR="#000000">In
RTKLIB, the tropospheric zenith hydro-static delay is given by
Saastamoinen model (E.5.4) with the zenith angle  and relative
humidity . For the mapping function, RTKLIB employs NMF (Niell
mapping function) </FONT><FONT COLOR="#000000"><SUP>[70]</SUP></FONT><FONT COLOR="#000000">
as default. The zenith total delay  and the gradient parameters , (in
the case of &quot;Estimate ZTD+Grad&quot;) are estimated as unknown
parameters in the parameter estimation process. For the mapping
function, RTKLIB can uses GMF </FONT><FONT COLOR="#000000"><SUP>[71]</SUP></FONT><FONT COLOR="#000000">
by setting the compiler option -DIERS_MODEL since ver. 2.4.2.</FONT></P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<OL START=4>
	<LI><P STYLE="margin-bottom: 0in"><FONT COLOR="#000000">	Broadcast
	ionosphere model</FONT></P>
</OL>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in"><FONT COLOR="#000000">For
ionosphere correction for single frequency GNSS users, GPS and QZSS
navigation data include the following broadcast ionospheric
parameters.</FONT></P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><FONT COLOR="#000000">						(E.5.5)</FONT></P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in"><FONT COLOR="#000000">By
using these ionospheric parameters, the  ionospheric delay  (m) can
be derived the following procedure </FONT><FONT COLOR="#000000"><SUP>[1]</SUP></FONT><FONT COLOR="#000000">.
The model is often called as Klobuchar model.</FONT></P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><FONT COLOR="#000000">						(E.5.6)</FONT></P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><FONT COLOR="#000000">							(E.5.7)</FONT></P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><FONT COLOR="#000000">							(E.5.8)</FONT></P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><FONT COLOR="#000000">						(E.5.9)</FONT></P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><FONT COLOR="#000000">							(E.5.10)</FONT></P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><FONT COLOR="#000000">						(E.5.11)</FONT></P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><FONT COLOR="#000000">						(E.5.12)</FONT></P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><FONT COLOR="#000000">				(E.5.13)</FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in"><FONT COLOR="#000000">Corrections
by the broadcast ionosphere model are applied if the processing
option &quot;Ionosphere Correction&quot; is set to &quot;Broadcast&quot;
or &quot;QZSS Broadcast&quot;.</FONT></P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<OL START=5>
	<LI><P STYLE="margin-bottom: 0in"><FONT COLOR="#000000">	SBAS
	ionosphere model</FONT></P>
</OL>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><FONT COLOR="#000000">SBAS
corrections for ionospheric delay is provided by the message type 18
(ionospheric grid point masks) and the message type 26 (ionospheric
delay corrections).  RTKLIB uses the SBAS ionospheric correction if
the processing option &quot;Ionosphere Correction&quot; is set to
&quot;SBAS&quot; and these SBAS messages are provided in an input
file. For the algorithms for the model and the definition of IGPs
(ionospheric grid points), refer A.4.4.9 and A.4.4.10 of the SBAS
receiver specifications </FONT><FONT COLOR="#000000"><SUP>[8]</SUP></FONT><FONT COLOR="#000000">.</FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<OL START=6>
	<LI><P STYLE="margin-bottom: 0in"><FONT COLOR="#000000">	Single
	layer model</FONT></P>
</OL>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><FONT COLOR="#000000">The
ionosphere is often modeled as a simple single layer model shown in
Figure E.5-1. The single layer model is also called as a thin-shell
model. </FONT>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in; widows: 2; orphans: 2">Figure
E.5-1   Single Layer Ionosphere Model</P>
<P STYLE="margin-left: 0.37in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.37in; margin-bottom: 0in"><FONT COLOR="#000000">In
the model, the latitude  (rad) and the longitude  (rad) of the IPP
(ionospheric pierce point) can be derived from:</FONT></P>
<P STYLE="margin-left: 0.37in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.5in; margin-bottom: 0in"><FONT COLOR="#000000">							(E.5.14)</FONT></P>
<P STYLE="margin-left: 0.5in; margin-bottom: 0in"><FONT COLOR="#000000">						(E.5.15)</FONT></P>
<P STYLE="margin-left: 0.5in; margin-bottom: 0in"><FONT COLOR="#000000">								(E.5.16)</FONT></P>
<P STYLE="margin-left: 0.5in; margin-bottom: 0in"><FONT COLOR="#000000">					(E.5.17)</FONT></P>
<P STYLE="margin-left: 0.5in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.5in; margin-bottom: 0in"><FONT COLOR="#000000">or
	</FONT></P>
<P STYLE="margin-left: 0.62in; margin-bottom: 0in"><FONT COLOR="#000000">					(E.5.18a)</FONT></P>
<P STYLE="margin-left: 0.5in; margin-bottom: 0in"><FONT COLOR="#000000">(otherwise)</FONT></P>
<P STYLE="margin-left: 0.62in; margin-bottom: 0in"><FONT COLOR="#000000">		
				(E.5.18b)</FONT></P>
<P STYLE="margin-left: 0.37in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><FONT COLOR="#000000">where
 is the radius of the earth (m) and  is the height of the ionosphere
shell (m). RTKLIB usually uses the values  and . Note that the earth
surface or the ionosphere shell are approximated as a sphere in this
model.</FONT></P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><FONT COLOR="#000000">If
the VTEC (vertical total electron content) value at the IPPP and the
time  is given, the  ionospheric delay  (m) can be expressed as:</FONT></P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.37in; margin-bottom: 0in"><FONT COLOR="#000000">					(E.5.19)</FONT></P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><FONT COLOR="#000000">where
 is the carrier frequency of signals (Hz).</FONT></P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><FONT COLOR="#000000">The
VTEC values are provided in several formats or equations. RTKLIB
currently only supports the VTEC values provided by the IONEX format
</FONT><FONT COLOR="#000000"><SUP>[24]</SUP></FONT><FONT COLOR="#000000">.
In the IONEX format, the VTEC are expressed as the point values in a
latitude and longitude grid. RTKLIB interpolates these grid point
values in the IONEX data to an appropriate IPP position by a simple
bi-linear interpolation. These VTEC values are provided at every
epoch time intervals in the IONEX file. The time interpolation should
also be applied in the sun-fixed coordinates as:</FONT></P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.37in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><FONT COLOR="#000000">									(E.5.20)</FONT></P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><FONT COLOR="#000000">where
 and   are the time for the provided TEC data and  is the rotation
velocity of the sun to the earth. Correction by the single layer
model with IONEX data is applied if the processing option &quot;Ionosphere
Correction&quot; is set to &quot;IONEX TEC&quot; and IONEX data are
provided as input files only in the post-processing mode.</FONT></P>
<P STYLE="margin-left: 0.37in; margin-bottom: 0in"><BR>
</P>
<OL START=7>
	<LI><P STYLE="margin-bottom: 0in"><FONT COLOR="#000000">	Ionosphere-free
	LC (linear combination)</FONT></P>
</OL>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">To eliminate the
ionosphere effects in the GNSS signal measurements, a LC (linear
combination) of dual-frequency measurements is often utilized in GNSS
data  processing. The ionosphere-free LC of  and  pseudorange and
phase-range are expressed as:</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">							(E.5.21)</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">							(E.5.22)</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">where  and  are
the coefficients of the ionosphere free LC. The  and  are derived
from:</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in">								(E.5.23)</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in">								(E.5.24)</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">where  and  are
the frequencies (Hz) of  and  measurements. Current version RTKLIB
always uses  and  for GPS, GLONASS and QZSS,  and  for Galileo for
the ionosphere-free LC. If setting the processing option &quot;Ionosphere
Correction&quot; to &quot;Iono-Free LC&quot; in the Single or PPP
modes, the ionosphere-free LC is used for basic measurements to
eliminate the ionosphere term. Note that the ionosphere-free LC model
is not applied for the Kinematic, Static or Moving-base modes. Refer
the E.7 (6) for details.</P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
<BR>
</P>
<H2 CLASS="western" STYLE="page-break-before: always"><A NAME="__RefHeading__24457_755379278"></A><A NAME="_Toc352540092"></A>
E.6	Single Point Positioning</H2>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
<BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT COLOR="#000000">RTKLIB
employs an iterated weighted LSE (least square estimation) for the
&quot;Single&quot; (single point positioning) mode with or without
SBAS corrections.</FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<OL>
	<LI><P STYLE="margin-bottom: 0in"><FONT COLOR="#000000">	Linear LSE</FONT></P>
</OL>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><FONT COLOR="#000000">Assume
a measurement vector  are given and it can be modeled as the
following linear equations of an unknown parameter vector  and a
random measurement error vector . </FONT>
</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><FONT COLOR="#000000">								(E.6.1)</FONT></P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><FONT COLOR="#000000">The
least square cost function  is defined as the sum of the squared
measurement errors as:</FONT></P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><FONT COLOR="#000000">						(E.6.2)</FONT></P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><FONT COLOR="#000000">By
using (E.6.1) and (E.6.2), the cost function can be rewritten as:</FONT></P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><FONT COLOR="#000000">					(E.6.3)</FONT></P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><FONT COLOR="#000000">To
minimize the cost function, the gradient of  should be zero. Then</FONT></P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><FONT COLOR="#000000">				(E.6.4)</FONT></P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><FONT COLOR="#000000">It
gives so called a &quot;normal equation&quot; as:</FONT></P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><FONT COLOR="#000000">							(E.6.5)</FONT></P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><FONT COLOR="#000000">To
solve the normal equation, we can get the estimated unknown parameter
vector  by the LSE as:</FONT></P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><FONT COLOR="#000000">							(E.6.6)</FONT></P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><FONT COLOR="#000000">If
the weights of each measurements are given, the cost function (E.6.3)
can be rewritten by using a weight matrix .</FONT></P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><FONT COLOR="#000000">								(E.6.7)</FONT></P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><FONT COLOR="#000000">To
minimize the cost function , we can obtain the estimated unknown
parameter vector by the weighted LSE by the similar way for the
simple LSE as:</FONT></P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><FONT COLOR="#000000">							(E.6.8)</FONT></P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in">The
weight matrix  for the weighted LSE is often given as:</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><FONT COLOR="#000000">where
 is the a-priori standard deviation of the i-th measurement error.</FONT></P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<OL START=2>
	<LI><P STYLE="margin-bottom: 0in"><FONT COLOR="#000000">	Gauss-Newton
	iteration for non-linear LSE</FONT></P>
</OL>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><FONT COLOR="#000000">In
case that the measurements are not given as linear models, the
measurement equations can be written by a general non-linear vector
function as:</FONT></P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><FONT COLOR="#000000">								(E.6.9)</FONT></P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in">where
 is a measurement vector function of a parameters vector . The
equation can be extended by using Taylor series around an initial
parameter vector  as:</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><FONT COLOR="#000000">						(E.6.10)</FONT></P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><FONT COLOR="#000000">where
 is a partial derivatives matrix of with respect to  at:</FONT></P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><FONT COLOR="#000000">							(E.6.11)</FONT></P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><FONT COLOR="#000000">Assume
the initial parameters are adequately near the true values and the
second and further terms of the Taylor series can be neglected. We
can approximate (E.6.9) as:</FONT></P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><FONT COLOR="#000000">							(E.6.12)</FONT></P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><FONT COLOR="#000000">Then
we can obtain the following linear equation.</FONT></P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><FONT COLOR="#000000">							(E.6.13)</FONT></P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><FONT COLOR="#000000">By
applying linear weighted LSE (E.6.8) for (E.6.13), we can get the
normal equation for non-linear weighted LSE:</FONT></P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><FONT COLOR="#000000">						(E.6.14)</FONT></P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><FONT COLOR="#000000">So
we can obtain the estimated unknown parameter vector  by:</FONT></P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><FONT COLOR="#000000">						(E.6.15)</FONT></P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><FONT COLOR="#000000">If
the initial parameters  are not enough near the true values, we can
iteratively improve the estimated parameters like:</FONT></P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><FONT COLOR="#000000">								(E.6.16)</FONT></P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><FONT COLOR="#000000">					(E.6.17)</FONT></P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><FONT COLOR="#000000">If
the iteration is converged, we can obtain the final estimated
parameters as:</FONT></P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><FONT COLOR="#000000">								(E.6.18)</FONT></P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><FONT COLOR="#000000">The
iterated LSE is often called as Gauss-Newton method. Note that such
the iterations are not always converged by the simple Gauss-Newton
method especially for ill-conditioned measurement equations having
large non-linearity. In these cases, we should employ another
strategy for such non-linear LSE. The most popular way for the
non-linear LSE is LM (Levenberg-Marquardt) method </FONT><FONT COLOR="#000000"><SUP>[69]</SUP></FONT><FONT COLOR="#000000">.</FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<OL START=3>
	<LI><P STYLE="margin-bottom: 0in"><FONT COLOR="#000000">Estimation
	of receiver position and clock bias</FONT></P>
</OL>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><FONT COLOR="#000000">For
&quot;Single&quot; mode as &quot;Positioning Mode&quot;, the
following single-point positioning procedure is applied to obtain the
final solution by epoch-by-epoch basis. For an epoch time, the
unknown parameters vector  is defined as:</FONT></P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><FONT COLOR="#000000">							(E.6.19)</FONT></P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><FONT COLOR="#000000">The
pseudorange measurement vector  can be given as:</FONT></P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><FONT COLOR="#000000">							(E.6.20)</FONT></P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><FONT COLOR="#000000">where
 is the pseudorange measurement. If the processing option &quot;Ionosphere
Correction&quot; set to &quot;Iono-Free LC&quot;, the ionosphere-free
LC (linear combination) pseudorange defined in Appendix E.5 (7) is
used. In other cases, just the  pseudorange is used.</FONT></P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
<BR>
</P>
<P CLASS="western" ALIGN=CENTER STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
Figure E.6-1   Satellite Geometry for Single Point Positioning</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><FONT COLOR="#000000">The
measurement equation and its partial derivative matrix for the single
point positioning are formed as:</FONT></P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><FONT COLOR="#000000">				(F.6.21)</FONT></P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><FONT COLOR="#000000">where
the geometric range  and LOS vector  are given by E.3 (4) and E.3 (5)
with the satellite and receiver positions. The satellite positions 
and the clock biases  are also derived from the GNSS satellite
ephemerides and clocks described in E.4 according to the processing
option &quot;Satellite Ephemeris/Clock&quot;.</FONT></P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><FONT COLOR="#000000">To
solve the measurement equation to obtain the final estimated receiver
position and the receiver clock bias, RTKLIB employs the iterated
weighted LSE as:</FONT></P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><FONT COLOR="#000000">					(E.6.22)</FONT></P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><FONT COLOR="#000000">For
the initial parameter vector  for the iterated weighted LSE, just all
0 are used for the first epoch of the single point positioning. Once
a solution obtained, the position is used for the next epoch initial
receiver position. For the weight matrix , RTKLIB uses the following
formulas</FONT></P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><FONT COLOR="#000000">						(E.6.23)</FONT></P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><FONT COLOR="#000000">			(E.6.24)</FONT></P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><FONT COLOR="#000000">where:</FONT></P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><FONT COLOR="#000000">		:
satellite system error factor</FONT></P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><FONT COLOR="#000000">		
(1:GPS, Galileo, QZSS and BeiDou, 1.5: GLONASS, 3.0: SBAS)</FONT></P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><FONT COLOR="#000000">		:
code/carrier-phase error ratio</FONT></P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><FONT COLOR="#000000">,	:
carrier-phase error factor </FONT><FONT COLOR="#000000"><I>a</I></FONT><FONT COLOR="#000000">
and </FONT><FONT COLOR="#000000"><I>b</I></FONT><FONT COLOR="#000000">
(m)</FONT></P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><FONT COLOR="#000000"><I>	</I></FONT><FONT COLOR="#000000">:
standard deviation of ephemeris and clock error (m)</FONT></P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><FONT COLOR="#000000"><I>	</I></FONT><FONT COLOR="#000000">:
standard deviation of ionosphere correction model error (m)</FONT></P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><FONT COLOR="#000000"><I>	</I></FONT><FONT COLOR="#000000">:
standard deviation of troposphere correction model error (m)</FONT></P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><FONT COLOR="#000000"><I>	</I></FONT><FONT COLOR="#000000">:
standard deviation of code bias error (m)</FONT></P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><FONT COLOR="#000000">For
the standard deviation of ephemeris and clock error, URA (user range
accuracy) or similar indicators are used in RTKLIB. By several
iterations, the solution is converged in the normal case and the
estimated receiver position  and the receiver clock bias  are
obtained.</FONT></P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><FONT COLOR="#000000">							(E.6.25)</FONT></P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><FONT COLOR="#000000">The
estimated receiver clock bias  is not explicitly output to the
solution file. Instead, it is incorporated in the solution time-tag.
That means the solution time-tag indicates not the receiver time-tag
but the true signal reception time measured in GPST.</FONT></P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<OL START=4>
	<LI><P STYLE="margin-bottom: 0in">Estimation of receiver velocity
	and clock-drift</P>
</OL>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><FONT COLOR="#000000">If
Doppler frequency measurements of GNSS signals are given, receiver
velocities and clock-drifts can be estimated the following procedure.
</FONT><FONT COLOR="#000000">For an epoch time, the unknown
parameters vector   for the velocity estimation is defined as:</FONT></P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><FONT COLOR="#000000">							(E.6.26)</FONT></P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><FONT COLOR="#000000">where
 and  are the receiver velocity in ECEF (m/s) and the receiver
clock-drift (s/s), respectively. The range-rate measurement vector 
can be given as:</FONT></P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><FONT COLOR="#000000">					(E.6.27)</FONT></P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><FONT COLOR="#000000">where
 is the  Doppler frequency measurement of the satellite . RTKLIB
always uses  Doppler frequency measurements. These measurement
equations and its partial derivative matrix are formed as:</FONT></P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><FONT COLOR="#000000">					(F.6.28)</FONT></P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><FONT COLOR="#000000">The
range-rage  between the receiver and the satellite in these equations
is derived from:</FONT></P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><FONT COLOR="#000000">				(F.6.29)</FONT></P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><FONT COLOR="#000000">where
 and . By using the iterated LSE similar to the estimation of the
receiver position, we can obtain the receiver velocity and
clock-drift as:</FONT></P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><FONT COLOR="#000000">							(E.6.30)</FONT></P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><FONT COLOR="#000000">where
the weight matrix  is set to  (non-weighted LSE).</FONT></P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<OL START=5>
	<LI><P STYLE="margin-bottom: 0in">	Solution validation and RAIM FDE</P>
</OL>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">The estimated
receiver positions described in (3) might include invalid solutions
due to unmodeled measurement errors. To test whether the valid
solution or not and reject the invalid solutions, RTKLIB applies the
following validation after obtaining the receiver position estimated.
If the validation failed, the solution is rejected with warning
messages.</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in">					(E.6.31)</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in">							(E.6.32)</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in">							(E.6.33)</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in">							(E.6.34)</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">where  is the
number of estimated parameters and  is the number of measurements. 
is chi-square distribution of the degree of freedom  and  (0.1%).  is
geometric DOP (dilution of precision).  can be set as the processing
option &quot;Reject Threshold of GDOP&quot;.</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">In addition to the
solution validation described above, RAIM (receiver autonomous
integrity monitoring) FDE (fault detection and exclusion) function is
added in ver.2.4.2. If the processing option &quot;RAIM FDE&quot; is
enabled and the chi-squared test by (E.6.33) is failed, RTKLIB
retries the estimation by excluding one by one of the visible
satellites. After all of  retries, the estimated receiver position
with the minimum normalized squared residuals  is selected as the
final solution. In such scheme, an invalid measurement, which might
be due to satellite malfunction, receiver fault or large multipath,
is excluded as an outlier. Note that this feature does not effective
with two or more invalid measurements. It also needs two redundant
visible satellites, that means at least 6 visible satellites are
necessary to obtain the final solution.</P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
<BR>
</P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
<BR>
</P>
<H2 CLASS="western" STYLE="page-break-before: always"><A NAME="__RefHeading__24459_755379278"></A><A NAME="_Toc352540093"></A>
E.7	Kinematic, Static and Moving-Baseline</H2>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT COLOR="#000000">RTKLIB
employs EKF (extended Kalman filter) in order to obtain the final
solutions in DGPS/DGNSS, Static, Kinematic and Moving-baseline modes
in conjunction with the GNSS signal measurement models in Appendix
E.3 and the troposphere and ionosphere models in Appendix E.5.</FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<OL>
	<LI><P STYLE="margin-bottom: 0in">	EKF formulation <SUP>[65]</SUP></P>
</OL>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">By using EKF, a
state vector  for unknown model parameters and its covariance matrix 
can be estimated with a measurement vector  at an epoch  by:</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in">						(E.7.1)</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in">						(E.7.2)</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in">				(E.7.3)</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">where  and  are
the estimated state vector and its covariance matrix at the epoch
time . and  indicates before and after measurement update of EKF. , 
and  are the measurements model vector, the matrix of partial
derivatives and the covariance matrix of measurement errors,
respectively. Assuming the system-model linear, the time update of
the state vector and its covariance matrix for EKF is expressed as:</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in">							(E.7.4)</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in">						(E.7.5)</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in">where
 and  are the transition matrix and the covariance matrix of the
system noise from epoch time  to .</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<OL START=2>
	<LI><P STYLE="margin-bottom: 0in">	DD (double-difference)
	measurement model for short baseline</P>
</OL>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">For carrier-based
relative positioning with a short length (&lt; 10 km) baseline
between the rover  and the base-station , the following DD
measurement equations are generally used for the  phase-range and
pseudorange. In these equations, the satellite and receiver clock
biases, and the ionospheric and tropospheric effects and other minor
correction terms are almost eliminated by using DD technique.</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in">					(E.7.6)</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" ALIGN=CENTER STYLE="margin-bottom: 0in">Figure
E.7-1   DD (double-difference) Formulation</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in">where
the  is the carrier-phase correction terms, which can be neglected in
the short-baseline case except for the receiver PCV terms with
different antennas. To obtain the geometric range  in the equation,
the base-station position  is fixed to predetermined values except
for the moving-baseline case. 
</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in">Note
that the SD between receivers had better to be made between the
measurements with the same epoch time. However, the receivers are not
perfectly synchronized due to the different receiver clock biases. In
some typical cases, the sampling interval of the rover is different
from the base station like 10 Hz and 1 Hz. To control the SD, RTKLIB
takes a simple criterion to select a measurement pair. RTKLIB simply
selects the last measurement before or equal to the epoch time of the
rover measurement. The epoch time difference between the rover and
the base station is sometimes called as &quot;Age of Differential&quot;.
 As the time difference grows, the accuracy of the solution is
gradually degraded due to the satellite clock drift and the variation
of ionosphere delay. To compensate only the satellite clock drift,
RTKLIB corrects the SD measurement by using broadcast SV clock
parameters. The maximum &quot;Age of Differential&quot; is set as the
processing option &quot;MAX Age of Diff&quot;.</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in">As
to the satellite-side SD generation, RTKLIB selects a reference
satellite with the maximum elevation angle on the epoch-by-epoch
basis. Note that no satellite-side SD is generated between satellites
of different navigation systems like between GPS and GLONASS. It is
because that the receiver usually has different group delays for the
signal of different navigation system even if they have the same
carrier frequency . The group delay difference in receivers is called
as a receiver ISB (inter system bias).</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in">Assuming
the use of triple-frequency GPS/GNSS receivers for both of the rover
and the base-station, the unknown state vector  to be estimated can
be defined as:</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in">						(E.7.7)</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in">where
 is  SD (single-difference) carrier-phase biases (cycle). As the
RTKLIB implementation, it internally uses SD carrier-phase biases
instead of DD to avoid bothersome hand-over handling of reference
satellites. The SD biases also assist to resolve integer ambiguities
in GLONASS FDMA signals.</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in">The
measurement vector  is also defined with DD phase-range and
pseudorange measurements as:</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in">						(E.7.8)</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in">where:</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<OL START=3>
	<LI><P STYLE="margin-bottom: 0in">Measurement update of EKF for
	short baseline</P>
</OL>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">By using the
equation (E.7.6), the measurement model vector , the matrix of
partial derivatives  and the covariance matrix of measurement errors 
can be written as:</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in">					(E.7.9)</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in">				(E.7.10)</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in">		(E.7.11)</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in">where:</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in"> :
SD (single-differencing) matrix</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in"> :
standard deviation of  phase-range measurement error (m)</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in"> :
standard deviation of  pseudorange measurement error (m)</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in">By
solving the EKF formulas (E.7.1) with these equations, the estimated
rover antenna position, velocity and float SD carrier-phase biases
the epoch time  are obtained.</P>
<P CLASS="western" STYLE="margin-left: 0.5in; margin-bottom: 0in"><BR>
</P>
<OL START=4>
	<LI><P STYLE="margin-bottom: 0in">Time update of EKF</P>
</OL>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in">For
the kinematic positioning mode with receiver dynamics (Positioning
Mode = Kinematic and REC Dynamics = ON) in RTKLIB, the time update of
EKF (E.7.2) is expressed with:</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in">,		(E.7.12)</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in">where:</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in">and
is GPS/GNSS receiver sampling interval (s),  are the standard
deviations of east, north and up components of the rover velocity
system noises (m/s/).</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in">For
the pure kinematic mode without receiver dynamics (Positioning Mode =
Kinematic and REC Dynamics = OFF), equations (E.7.9) is be replaced
by:</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in">,		(E.7.13)</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in">To
avoid numerical instability by adding infinite process noises to the
variances of the receiver position, the receiver position states are
instead reset to the initial guess values at every epochs and
adequately large process noises (10<SUP>4</SUP> m <SUP>2</SUP>) are
added to the variance in RTKLIB. The initial position is derived from
the single point positioning process which is used to avoid the
iteration for non-linear signal measurement model.</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in">In
the static mode (Positioning Mode = Static), equations (F.7.10) is
simply replaced by:</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in">,		(E.7.14)</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in">In
the instantaneous ambiguity resolution mode (Integer Ambiguity
Resolution = Instantaneous), the time update of the SD carrier-phase
biases  are handled in a little different way from described above.
In this mode, values of the carrier-phase bias states are not
succeeded to the next epoch by the EKF time update. The biases are
reset to the initial guess values at every epochs and adequately
large process noises (10<SUP>4</SUP> m<SUP>2</SUP>) are added to the
variance. If a cycle-slip is detected in the measurement data, the
state of corresponding SD carrier-phase bias is also reset to initial
value. RTKLIB detects the cycle-slips by LLI (loss of lock indicator)
in the input measurement data and geometry-free LC (linear
combination) phase jumps if the dual frequency measurements are
available. The cycle-slip threshold can be changed by the processing
option &quot;Slip Thres&quot;.</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<OL START=5>
	<LI><P STYLE="margin-bottom: 0in">Integer ambiguity resolution</P>
</OL>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">Once the estimated
states obtained in the EKF measurement update, the float
carrier-phase ambiguities can be resolved into integer values in
order to improve accuracy and convergence time (Integer Ambiguity Res
= Continuous, Instantaneous or Fix and Hold). At first, the estimated
states and their covariance matrix are transformed to DD forms by:</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in">						(E.7.15)</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in">						(E.7.16)</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in"> 
</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in">where:</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in">:
SD to DD transformation matrix</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in">In
this transformation, the SD carrier-phase biases are transferred to
the DD carrier-phase form in order to eliminate receiver initial
phase terms to obtain integer ambiguities  and their covariance . In
these formulas, the most appropriate integer vector  for the integer
ambiguities is obtained by solving an ILS (integer least square)
problem expressed as:</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in">						(E.7.17)</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in">To
solve the ILS problem, a well-known efficient search strategy LAMBDA
<SUP>[66]</SUP> and its extension MLAMBDA <SUP>[67]</SUP> are
employed in RTKLIB. LAMBDA and MLAMBDA offer the combination of a
linear transformation to shrink the integer vector search space and a
skillful tree-search procedure in the transformed space. The integer
vector solution by these procedures is validated by the following
simple &quot;Ratio-Test&quot;. In the &quot;Ratio-Test&quot;, the
ratio-factor , defined as the ratio of the weighted sum of the
squared residuals by the second best solution  to one by the best ,
is used to check the reliability of the solution. The validation
threshold  can be set by the processing option &quot;Min Ratio to Fix
Ambiguity&quot;. Current version RTKLIB just only supports a fixed
threshold value.</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in">					(E.7.18)</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in">After
the validation, the &quot;FIXED&quot; solution of the rover antenna
position and velocity  and  are obtained by solving the following
equation. If the validation failed, RTKLIB outputs the &quot;FLOAT&quot;
solution  and instead.</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in">						(E.7.19)</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in">In
case the processing option is set as the &quot;Fix and Hold&quot;
mode (Integer Ambiguity Resolution = Fix and Hold) and the fixed
solution properly validated by the previous test, the DD
carrier-phase bias parameters are tightly constraint to the fixed
integer values. For these purpose, RTKLIB inputs the following
&quot;pseudo&quot; measurements to EKF and updates EKF by (F.7.1).</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in">								(E.7.20)</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in">								(E.7.21)</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in">								(E.7.22)</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in">							(E.7.23)</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in">where:</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in">:
SD to DD transformation matrix</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in">	:
constraint to fixed integer ambiguities (= 0.001 cycle).</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in">The
&quot;Fix and Hold&quot; mode was firstly introduced in RTKLIB ver.
2.4.0 in order to improve the fixing ratio especially in the
kinematic mode to tracking moving receivers.</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<OL START=6>
	<LI><P STYLE="margin-bottom: 0in">	Long baseline DD measurement
	model</P>
</OL>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">For the long
baseline processing between the rover  and the base station , the
following DD measurement equations can be formed similar to the short
baseline DD model.</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in">				(E.7.24)</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">where the terms 
and  as the ionosphere delay (m) and troposphere delay (m) are added
to the short baseline DD model. Precise ephemerides for satellite
positions should be used to mitigate the broadcast ephemeris error
for the baseline over 100 km. In the carrier phase correction terms ,
the earth tides effects should be taken account for the longer
baseline than 500 km. To eliminate the ionosphere terms, an
ionosphere-free LC (linear combination) is sometimes formed. However,
RTKLIB does not use such explicit LC but does directly estimate the
ionosphere terms with dual or triple frequency measurements by EKF
for baseline processing.</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">The unknown state
vector  for the long baseline case can also be settled as:</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in">				(E.7.25)</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">where and  are ZTD
(zenith total delay) at the rover and base-station sites, , ,  and 
are the north and east components of tropospheric gradients. is the
SD vertical ionospheric delay in  frequency (m) as well.</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">The measurement
model vector  and the matrix of partial derivatives  can be written
as:</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in">					(E.7.26)</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in">				(E.7.27)</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in">						(E.7.28)</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in">			(E.7.29)</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">where:</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">The time update of
EKF for the long-baseline case is expressed as:</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in">				(E.7.30)</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in">					(E.7.31)</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">where  and  are
the process noise covariance matrixes of the ionosphere and the
troposphere terms. In the equation, the ZTD and gradient parameters
for the rover and the base-station and SD vertical ionospheric delays
for each satellites are simply modeled as random-walk. In addition to
estimate ionosphere and troposphere terms, a &quot;Partial fixing&quot;
feature was added for long baseline processing in version 2.4.1.  It
means that only the some partial portion of all ambiguities are
resolved into integer values. Other ambiguities except for the fixed
are still pending as float values. To determine whether a ambiguity
fixed or not fixed, a simple criterion by using the satellite
elevation angle is implemented in RTKLIB. If a satellite is under a
threshold of the elevation, the ambiguities of the satellite are not
fixed. Only the ambiguities of satellites over the threshold are
resolved to integer. The elevation threshold for the ambiguity
resolution can be set as the processing option &quot;Min Elevation to
Fix Amb&quot; as well as &quot;Min Elevation to Hold Amb&quot; to
control the &quot;Fix and Hold&quot; feature.</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<OL START=7>
	<LI><P STYLE="margin-bottom: 0in">	Moving-baseline model</P>
</OL>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">The moving
baseline mode is usually used if both of the rover and the base
station receivers are moving and the only relative position of the
rover with respect to the base station is required. The moving-
baseline mode can be utilized to determine the precise attitude by
mounting two antennas to a moving platform. In RTKLIB, the
moving-baseline mode is applied if the processing option &quot;Positioning
Mode&quot; is set to &quot;Moving-Base&quot;.</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">In the
moving-baseline mode, the base-station position is not fixed but is
estimated by the single point positioning process on epoch-by-epoch
basis. Once the base station position is obtained, the base station
position fixed to the estimate position and the rover position is
estimated by short baseline kinematic mode described in (1)-(5). In
this case only the relative position is meaningful, that means the
absolute position solutions of rover and base-station have only the
accuracy as same as the solution by the point pointing mode.</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">In addition to the
simple implementation for the moving-baseline mode, RTKLIB corrects
the time difference between the rover and the base station. The rover
receiver and the base station receiver are not synchronized. The
receiver clock difference usually reaches 2 ms as maximum. The
unsynchronized clocks bring the accuracy degradation in case of very
fast moving platform. To correct the clock difference, the base
station position  is corrected before the baseline processing by:</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in">						(E.7.32)</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">where  and  are
the signal reception time at the rover and the base station estimated
by the single point positioning process.  is also the velocity of the
base station estimated with Doppler measurements. For the attitude
determination by the moving baseline mode, the baseline length
constraint can be applied if the processing option &quot;Baseline
Length Constraint&quot; enabled. The constraint applies the following
pseudo-measurement in the EKF measurement update.</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in">								(E.7.33)</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in">							(E.7.34)</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in">							(E.7.35)</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in">								(E.7.36)</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">where  is the
given pre-determined baseline length (m) and  is the constraint of
the baseline length (m). To cope with the non-linearity in case of a
very short length baseline, iterative measurement update of EKF is
supported by setting the processing option &quot;Number of Filter
Iteration&quot; to more than 1.</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
<BR>
</P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
<BR>
</P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-bottom: 0in; widows: 2; orphans: 2; page-break-before: always"><A NAME="_Toc352540094"></A>
<FONT FACE="Lucida Sans Unicode, serif"><FONT SIZE=3><SPAN LANG="en-US">E.8	PPP
(Precise Point Positioning)</SPAN></FONT></FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><FONT COLOR="#000000">In
PPP modes, RTKLIB also use EKF estimation process similar to the
schemes described in Appendix E.7. The difference from the baseline
processing, PPP employs ZD (zero-difference) measurement equations
like the single point positioning model instead of DD.</FONT></P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<OL>
	<LI><P STYLE="margin-bottom: 0in"><FONT COLOR="#000000">	ZD
	measurement models for PPP</FONT></P>
</OL>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in">The
ionosphere-free LC phase-range  and pseudorange  measurements for the
satellite   are expressed by using (E.3.4) and (E.3.2) as:</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in">				(E.8.1)</P>
<P STYLE="margin-left: 0.29in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.29in; margin-bottom: 0in"><FONT COLOR="#000000">where
the ionosphere terms in (E.3.4) and (E.3.2) are eliminated by forming
the ionosphere-free LC described in E.5 (7).  is the carrier-phase
bias in m and  is the ionosphere-free LC of  and  carrier-phase
correction terms expressed as:</FONT></P>
<P STYLE="margin-left: 0.29in; margin-bottom: 0in"><BR>
</P>
<P CLASS="western" ALIGN=LEFT STYLE="margin-left: 0.38in; margin-bottom: 0in; widows: 2; orphans: 2">
									(E.8.2)</P>
<P STYLE="margin-left: 0.29in; margin-bottom: 0in"><BR>
</P>
<OL START=2>
	<LI><P STYLE="margin-bottom: 0in"><FONT COLOR="#000000">	Receiver
	antenna phase center model</FONT></P>
</OL>
<P STYLE="margin-left: 0.29in; margin-bottom: 0in"><FONT COLOR="#000000">Figure
E.8-1 shows the receiver antenna PCO (phase center offset) and PCV
(phase center variation). The antenna PCO is defined as the relative
position of the receiver antenna phase center with respect to the ARP
(antenna reference point). The PCV is defined as the excess phase
delay by the antenna depending on the elevation and azimuth angle.
The PCO and PCV values for various antenna types have been measured
by the appropriate antenna calibration process and provided by some
standard formats. Current version RTKLIB supports the NGS PCV and the
ANTEX format for the antenna model including PCO and PCV data. The
PCO value is usually provide in the local coordinates at the receiver
position. So the  PCO of the receiver antenna in ECEF  is expressed
as:</FONT></P>
<P STYLE="margin-left: 0.29in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.42in; margin-bottom: 0in"><FONT COLOR="#000000">							(E.8.3)</FONT></P>
<P STYLE="margin-left: 0.29in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.29in; margin-bottom: 0in"><FONT COLOR="#000000">where
is the ECEF to local coordinates rotation matrix given by (E.2.10)
and  is  receiver antenna PCO expressed in the local coordinates. The
 receiver antenna PCV  at the elevation angle  is derived by the
linear interpolation of given PCV values depending on the elevation
angles as:</FONT></P>
<P STYLE="margin-left: 0.29in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.42in; margin-bottom: 0in"><FONT COLOR="#000000">			(E.8.4)</FONT></P>
<P STYLE="margin-left: 0.29in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.29in; margin-bottom: 0in"><FONT COLOR="#000000">where
.</FONT></P>
<P STYLE="margin-left: 0.29in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" ALIGN=CENTER STYLE="margin-bottom: 0in">Figure
F.8-1   Receiver Antenna Phase Center</P>
<P STYLE="margin-left: 0.29in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.29in; margin-bottom: 0in"><BR>
</P>
<OL START=3>
	<LI><P STYLE="margin-bottom: 0in"><FONT COLOR="#000000">	Satellite
	antenna phase center model</FONT></P>
</OL>
<P STYLE="margin-left: 0.29in; margin-bottom: 0in"><FONT COLOR="#000000">Figure
F.8-1 shows the GNSS satellite antenna PCO and PCV, which are also
provided as the ANTEX file typically by IGS (international GNSS
service) like the receiver antenna. RTKLIB also can import such the
antenna model for satellites. The satellite antenna PCO is usually
given in satellite fixed coordinates with respect  to the satellite
CoM (center of mass) shown in Figure F.8-3. So the satellite antenna
PCO in the satellite fixed coordinates should be transferred to ECEF
coordinates. The PCV is also expressed with respect to the nadir
angle.</FONT></P>
<P STYLE="margin-left: 0.29in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.29in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" ALIGN=CENTER STYLE="margin-bottom: 0in">Figure
F.8-2   Satellite Antenna Phase Center</P>
<P CLASS="western" ALIGN=CENTER STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><FONT COLOR="#000000">Figure
F.8.3   Satellite Body-Fixed Coordinate System</FONT></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><FONT COLOR="#000000">Assuming
the nominal satellite attitude control mode, the coordinates
transformation matrix  from the satellite body-fixed coordinates to
ECEF coordinates is given as:</FONT></P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><FONT COLOR="#000000">								(E.8.5)</FONT></P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><FONT COLOR="#000000">								(E.8.6)</FONT></P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><FONT COLOR="#000000">								(E.8.7)</FONT></P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><FONT COLOR="#000000">								(E.8.8)</FONT></P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><FONT COLOR="#000000">							(E.8.9)</FONT></P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><FONT COLOR="#000000">where
 is the sun position in ECEF coordinates. The nadir angle  can also
be derived as:</FONT></P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><FONT COLOR="#000000">							(E.8.10)</FONT></P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<OL START=4>
	<LI><P STYLE="margin-bottom: 0in"><FONT COLOR="#000000">	Site
	displacement by earth tides</FONT></P>
</OL>
<P STYLE="margin-left: 0.29in; margin-bottom: 0in"><FONT COLOR="#000000">The
position of a receiver fixed to the ground is varied by the earth
tide effects. The tides effects are usually neglected for the
baseline analysis because the DD can cancel the almost all of the
effects. However, in the PPP mode, the effect should be incorporated
in the model because the amplitude sometimes reaches several 10 cm as
the vertical component. Figure E.8-2 shows the example of the site
displacement effect by earth tides.</FONT></P>
<P STYLE="margin-left: 0.29in; margin-bottom: 0in"><BR>
</P>
<P CLASS="western" ALIGN=CENTER STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" ALIGN=CENTER STYLE="margin-bottom: 0in">Figure
E.8-2   Displacement by Earth Tides</P>
<P STYLE="margin-left: 0.29in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.29in; margin-bottom: 0in"><FONT COLOR="#000000">In
current version RTKLIB, solid earth tides, OTL (ocean tide loading)
and pole tides are modeled and considered if the processing option
&quot;Earth Tide Correction&quot; to &quot;Solid&quot; or
&quot;Solid/OTL&quot;. The earth tide models is based on IERS
Conventions 1996 </FONT><FONT COLOR="#000000"><SUP>[73]</SUP></FONT><FONT COLOR="#000000">.
By setting the compiler option -DIERS_MODEL and rebuilding APs,
RTKLIB uses the IERS Conventions 2010 </FONT><FONT COLOR="#000000"><SUP>[74]</SUP></FONT><FONT COLOR="#000000">
solid earth tides model by linking the FORTRAN subroutine
DEHANTTIDEINEL provided as IERS. For the OTL model, OTL coefficients
as provided as the BLQ format </FONT><FONT COLOR="#000000"><SUP>[63]</SUP></FONT><FONT COLOR="#000000">
 should be input as specified as the processing option &quot;OTL BLQ
File&quot;.</FONT></P>
<P STYLE="margin-left: 0.29in; margin-bottom: 0in"><BR>
</P>
<OL START=5>
	<LI><P STYLE="margin-bottom: 0in"><FONT COLOR="#000000">	Phase
	windup correction</FONT></P>
</OL>
<P STYLE="margin-left: 0.29in; margin-bottom: 0in"><FONT COLOR="#000000">The
phase windup effect is the phase advance and delay by the relative
rotation between the receiver and satellite antennas. The phase
windup is modeled as:</FONT></P>
<P STYLE="margin-left: 0.29in; margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in"><FONT COLOR="#000000">							(E.8.11)</FONT></P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in"><FONT COLOR="#000000">							(E.8.12)</FONT></P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in"><FONT COLOR="#000000">						(E.8.13)</FONT></P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in"><FONT COLOR="#000000">						(E.8.14)				(E.8.15)</FONT></P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in"><FONT COLOR="#000000">where
 is the integer ambiguity, which is determined as to avoiding
cycle-jumps.</FONT></P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<OL START=6>
	<LI><P STYLE="margin-bottom: 0in"><FONT COLOR="#000000">Estimation
	of receiver position by PPP</FONT></P>
</OL>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">By using EKF, the
unknown state vector  for the PPP case is settled as:</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in">						(E.8.16)</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">where is ZTD
(zenith total delay),  and  are the north and east components of
tropospheric gradients.  is ionosphere-free LC of ZD
(zero-differenced) carrier-phase biases (m).</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in">The
measurement vector  is also defined with ZD ionosphere-free LC
phase-range and pseudorange measurements with (E.5.21) and (E.5.22)
as:</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in">							(E.8.17)</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-left: 0.25in; margin-bottom: 0in">where:</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">The measurement
model vector  and the matrix of partial derivatives  can be written
as:</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in">							(E.8.18)</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in">					(E.8.19)</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in">						(E.8.20)</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in">						(E.8.21)</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in">							(E.8.22)</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.25in; margin-bottom: 0in">where:</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><BR>
</P>
<P STYLE="margin-left: 0.38in; margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in"> :
standard deviation of  phase-range measurement error (m)</P>
<P CLASS="western" STYLE="margin-left: 0.38in; margin-bottom: 0in"> :
standard deviation of  pseudorange measurement error (m)</P>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-left: 0.13in; margin-bottom: 0in">By
using the EKF formulation and the similar time update processes
described in E.7, the unknown parameters including the receiver
position and velocity, the receiver clock bias, the troposphere
parameters and the ionosphere-free LC carrier-phase biases are
estimated.</P>
<P CLASS="western" STYLE="margin-left: 0.13in; margin-bottom: 0in"><BR>
</P>
<P CLASS="western" STYLE="margin-left: 0.13in; margin-bottom: 0in">Note
that to resolve the integer ambiguity in the carrier-phase biases
like the baseline processing cases, the additional information for
the satellite-side FCB (fractional cycle bias) is needed. The process
is sometimes called as PPP-AR (ambiguity resolution). Current version
RTKLIB only supports the wide-lane FCB and the IRC (integer recovery
clock) products provided by CNES. The implementation is experimental
and unstable. The PPP-AR feature is enabled in case of the processing
option &quot;Integer Ambiguity Resolution&quot; is set to &quot;PPP-AR&quot;
only in the post-processing mode.</P>
<P CLASS="western" ALIGN=CENTER STYLE="margin-bottom: 0in; widows: 2; orphans: 2">
<BR>
</P>
<P STYLE="margin-bottom: 0in"><BR>
</P>
<H1 CLASS="western" STYLE="page-break-before: always"><A NAME="__RefHeading__24461_755379278"></A><A NAME="_Toc352540095"></A>
Appendix F	GNSS Signal Specifications</H1>
<P CLASS="western" STYLE="margin-bottom: 0in"><BR>
</P>
<TABLE WIDTH=924 BORDER=1 BORDERCOLOR="#00000a" CELLPADDING=7 CELLSPACING=1 FRAME=HSIDES RULES=ROWS>
	<COL WIDTH=51>
	<COL WIDTH=45>
	<COL WIDTH=43>
	<COL WIDTH=19>
	<COL WIDTH=39>
	<COL WIDTH=39>
	<COL WIDTH=59>
	<COL WIDTH=45>
	<COL WIDTH=34>
	<COL WIDTH=39>
	<COL WIDTH=33>
	<COL WIDTH=27>
	<COL WIDTH=45>
	<COL WIDTH=27>
	<COL WIDTH=27>
	<COL WIDTH=27>
	<COL WIDTH=68>
	<THEAD>
		<TR>
			<TD ROWSPAN=2 WIDTH=51>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">System</FONT></P>
			</TD>
			<TD ROWSPAN=2 WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">Freq.
				(MHz)</FONT></P>
			</TD>
			<TD ROWSPAN=2 WIDTH=43>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">Signal</FONT></P>
			</TD>
			<TD ROWSPAN=2 WIDTH=19>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="margin-bottom: 0in; widows: 0; orphans: 0">
				<FONT SIZE=1 STYLE="font-size: 8pt">Band</FONT></P>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="margin-bottom: 0in; widows: 0; orphans: 0">
				<FONT SIZE=1 STYLE="font-size: 8pt">Width</FONT></P>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">(MHz)</FONT></P>
			</TD>
			<TD ROWSPAN=2 WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">I/Q</FONT></P>
			</TD>
			<TD ROWSPAN=2 WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="margin-bottom: 0in; widows: 0; orphans: 0">
				<FONT SIZE=1 STYLE="font-size: 8pt">Min. Power</FONT></P>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">(dBW)</FONT></P>
			</TD>
			<TD ROWSPAN=2 WIDTH=59>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">Modulation</FONT></P>
			</TD>
			<TD COLSPAN=5 WIDTH=238>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">Spreading
				Code</FONT></P>
			</TD>
			<TD COLSPAN=4 WIDTH=171>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">Navigation
				Data</FONT></P>
			</TD>
			<TD WIDTH=68>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">Notes</FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="margin-bottom: 0in; widows: 0; orphans: 0">
				<FONT SIZE=1 STYLE="font-size: 8pt">Primary</FONT></P>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">(chips)</FONT></P>
			</TD>
			<TD WIDTH=34>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="margin-bottom: 0in; widows: 0; orphans: 0">
				<FONT SIZE=1 STYLE="font-size: 8pt">Second</FONT></P>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">(chips)</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">Rate
				(Mcps)</FONT></P>
			</TD>
			<TD WIDTH=33>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">Period</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">ENC</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">Data</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="margin-bottom: 0in; widows: 0; orphans: 0">
				<FONT SIZE=1 STYLE="font-size: 8pt">Rate</FONT></P>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">(sps)</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="margin-bottom: 0in; widows: 0; orphans: 0">
				<FONT SIZE=1 STYLE="font-size: 8pt">Rate</FONT></P>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">(bps)</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">FEC</FONT></P>
			</TD>
			<TD WIDTH=68 VALIGN=TOP>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
		</TR>
	</THEAD>
	<TBODY>
		<TR>
			<TD ROWSPAN=12 WIDTH=51 HEIGHT=3>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">GPS</FONT><FONT SIZE=1 STYLE="font-size: 8pt">
				</FONT><SUP><FONT SIZE=1 STYLE="font-size: 8pt">[1][2][3]</FONT></SUP></P>
			</TD>
			<TD ROWSPAN=5 WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">1575.42</FONT></P>
			</TD>
			<TD WIDTH=43>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">L1C/A</FONT></P>
			</TD>
			<TD WIDTH=19>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">2.046</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">Q</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-158.5</FONT></P>
			</TD>
			<TD WIDTH=59>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">BPSK
				(1)</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">1,023</FONT></P>
			</TD>
			<TD WIDTH=34>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">1.023</FONT></P>
			</TD>
			<TD WIDTH=33>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">1ms</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">NAV</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">50</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">50</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=68>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=43>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">L1P(Y)</FONT></P>
			</TD>
			<TD WIDTH=19>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">20.46</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">I</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-161.5</FONT></P>
			</TD>
			<TD WIDTH=59>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">BPSK
				(10)</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">1week</FONT></P>
			</TD>
			<TD WIDTH=34>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">10.23</FONT></P>
			</TD>
			<TD WIDTH=33>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">1week</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">(Y)</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">NAV</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">50</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">50</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=68>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=43>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">L1M</FONT></P>
			</TD>
			<TD WIDTH=19>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">?</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">?</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">?</FONT></P>
			</TD>
			<TD WIDTH=59>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">BOC
				(10,5)</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">?</FONT></P>
			</TD>
			<TD WIDTH=34>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">?</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">5.115</FONT></P>
			</TD>
			<TD WIDTH=33>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">?</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">Y</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">?</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">?</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">?</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">?</FONT></P>
			</TD>
			<TD WIDTH=68>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">Block
				IIR-M-</FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=43>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">L1C-D</FONT></P>
			</TD>
			<TD WIDTH=19>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">30.69</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">I</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-163</FONT></P>
			</TD>
			<TD WIDTH=59>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">BOC
				(1,1)</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">10,230</FONT></P>
			</TD>
			<TD WIDTH=34>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">1.023</FONT></P>
			</TD>
			<TD WIDTH=33>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">10ms</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">CNAV-2</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">100</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">50</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">1/2</FONT></P>
			</TD>
			<TD WIDTH=68>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">Block
				III-</FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=43>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">L1C-P</FONT></P>
			</TD>
			<TD WIDTH=19>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">30.69</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">I</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-158.25</FONT></P>
			</TD>
			<TD WIDTH=59>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">TMBOC
				(6,1,1/11)</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">10,230</FONT></P>
			</TD>
			<TD WIDTH=34>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">1,800</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">1.023</FONT></P>
			</TD>
			<TD WIDTH=33>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">18s</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=68>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">Block
				III-</FONT></P>
			</TD>
		</TR>
		<TR>
			<TD ROWSPAN=5 WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">1227.6</FONT></P>
			</TD>
			<TD WIDTH=43>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">L2C/A</FONT></P>
			</TD>
			<TD WIDTH=19>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">2.046</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">Q</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-160.0</FONT></P>
			</TD>
			<TD WIDTH=59>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">BPSK
				(1)</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">1,023</FONT></P>
			</TD>
			<TD WIDTH=34>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">1.023</FONT></P>
			</TD>
			<TD WIDTH=33>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">1ms</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">(NAV)</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-50</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-50</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=68>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">Block
				IIR-M-</FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=43>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">L2P(Y)</FONT></P>
			</TD>
			<TD WIDTH=19>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">20.46</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">I</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="margin-bottom: 0in; widows: 0; orphans: 0">
				<FONT SIZE=1 STYLE="font-size: 8pt">-</FONT><FONT COLOR="#333333"><FONT SIZE=1 STYLE="font-size: 8pt">164.5/</FONT></FONT></P>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT><FONT COLOR="#333333"><FONT SIZE=1 STYLE="font-size: 8pt">161.5</FONT></FONT></P>
			</TD>
			<TD WIDTH=59>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">BPSK
				(10)</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">1week</FONT></P>
			</TD>
			<TD WIDTH=34>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">10.23</FONT></P>
			</TD>
			<TD WIDTH=33>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">1week</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">(Y)</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">(NAV)</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-50</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-50</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=68>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=43>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">L2M</FONT></P>
			</TD>
			<TD WIDTH=19>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">?</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">?</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">?</FONT></P>
			</TD>
			<TD WIDTH=59>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">BOC
				(10,5)</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">?</FONT></P>
			</TD>
			<TD WIDTH=34>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">?</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">5.115</FONT></P>
			</TD>
			<TD WIDTH=33>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">?</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">Y</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">?</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">?</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">?</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">?</FONT></P>
			</TD>
			<TD WIDTH=68>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">Block
				IIR-M-</FONT></P>
			</TD>
		</TR>
		<TR>
			<TD ROWSPAN=2 WIDTH=43>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">L2C</FONT></P>
			</TD>
			<TD ROWSPAN=2 WIDTH=19>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">2.046</FONT></P>
			</TD>
			<TD ROWSPAN=2 WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">Q/I</FONT></P>
			</TD>
			<TD ROWSPAN=2 WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-160.0</FONT></P>
			</TD>
			<TD ROWSPAN=2 WIDTH=59>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">BPSK
				(1)</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">10,230</FONT></P>
			</TD>
			<TD WIDTH=34>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">0.5115</FONT></P>
			</TD>
			<TD WIDTH=33>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">20ms</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">(CNAV)</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-50</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-25</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">1/2</FONT></P>
			</TD>
			<TD ROWSPAN=2 WIDTH=68>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="margin-bottom: 0in; widows: 0; orphans: 0">
				<FONT SIZE=1 STYLE="font-size: 8pt">time mux,</FONT></P>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">Block
				IIR-M-</FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">767,250</FONT></P>
			</TD>
			<TD WIDTH=34>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">0.5115</FONT></P>
			</TD>
			<TD WIDTH=33>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">1.5s</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
		</TR>
		<TR>
			<TD ROWSPAN=2 WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">1176.45</FONT></P>
			</TD>
			<TD WIDTH=43>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">L5-I</FONT></P>
			</TD>
			<TD WIDTH=19>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">20.46</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">I</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="margin-bottom: 0in; widows: 0; orphans: 0">
				<FONT SIZE=1 STYLE="font-size: 8pt">-</FONT><FONT COLOR="#333333"><FONT SIZE=1 STYLE="font-size: 8pt">157.9/</FONT></FONT></P>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT><FONT COLOR="#333333"><FONT SIZE=1 STYLE="font-size: 8pt">157.0</FONT></FONT></P>
			</TD>
			<TD WIDTH=59>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">BPSK
				(10)</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">10,230</FONT></P>
			</TD>
			<TD WIDTH=34>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">10</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">10.23</FONT></P>
			</TD>
			<TD WIDTH=33>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">10ms</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">CNAV</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">100</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">50</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">1/2</FONT></P>
			</TD>
			<TD WIDTH=68>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">Block
				IIF-</FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=43>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">L5-Q</FONT></P>
			</TD>
			<TD WIDTH=19>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">20.46</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">Q</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="margin-bottom: 0in; widows: 0; orphans: 0">
				<FONT SIZE=1 STYLE="font-size: 8pt">-</FONT><FONT COLOR="#333333"><FONT SIZE=1 STYLE="font-size: 8pt">157.9/</FONT></FONT></P>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT><FONT COLOR="#333333"><FONT SIZE=1 STYLE="font-size: 8pt">157.0</FONT></FONT></P>
			</TD>
			<TD WIDTH=59>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">BPSK
				(10)</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">10,230</FONT></P>
			</TD>
			<TD WIDTH=34>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">20</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">10.23</FONT></P>
			</TD>
			<TD WIDTH=33>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">20ms</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=68>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">Block
				IIF-</FONT></P>
			</TD>
		</TR>
		<TR>
			<TD ROWSPAN=6 WIDTH=51 HEIGHT=3>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">GLONASS</FONT><FONT SIZE=1 STYLE="font-size: 8pt">
				</FONT><SUP><FONT SIZE=1 STYLE="font-size: 8pt">[4]</FONT></SUP><SUP><FONT SIZE=1 STYLE="font-size: 8pt">
				</FONT></SUP>
				</P>
			</TD>
			<TD ROWSPAN=2 WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="margin-bottom: 0in; widows: 0; orphans: 0">
				<FONT SIZE=1 STYLE="font-size: 8pt">1602.00+</FONT></P>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">0.5625K</FONT></P>
			</TD>
			<TD WIDTH=43>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">L1C/A&nbsp;</FONT></P>
			</TD>
			<TD WIDTH=19>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">1.022</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">I</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-161.0</FONT></P>
			</TD>
			<TD WIDTH=59>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">BPSK</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">511</FONT></P>
			</TD>
			<TD WIDTH=34>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">0.511</FONT></P>
			</TD>
			<TD WIDTH=33>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">1ms</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">NAV</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">50</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">50</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=68>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=43>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">L1P</FONT></P>
			</TD>
			<TD WIDTH=19>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">10.22</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">Q</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">?</FONT></P>
			</TD>
			<TD WIDTH=59>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">BPSK</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">5,110,000</FONT></P>
			</TD>
			<TD WIDTH=34>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">5.11</FONT></P>
			</TD>
			<TD WIDTH=33>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">1s</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">(Y)</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">NAV</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">50</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">50</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=68>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD ROWSPAN=2 WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="margin-bottom: 0in; widows: 0; orphans: 0">
				<FONT SIZE=1 STYLE="font-size: 8pt">1246.00+</FONT></P>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">0.4375K</FONT></P>
			</TD>
			<TD WIDTH=43>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">L2C/A&nbsp;</FONT></P>
			</TD>
			<TD WIDTH=19>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">1.022</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">I</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-167.0</FONT></P>
			</TD>
			<TD WIDTH=59>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">BPSK</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">511</FONT></P>
			</TD>
			<TD WIDTH=34>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">0.511</FONT></P>
			</TD>
			<TD WIDTH=33>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">1ms</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">NAV</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">50</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">50</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=68>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=43>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">L2P&nbsp;</FONT></P>
			</TD>
			<TD WIDTH=19>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">10.22</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">Q</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">?</FONT></P>
			</TD>
			<TD WIDTH=59>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">BPSK</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">5,110,000</FONT></P>
			</TD>
			<TD WIDTH=34>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">5.11</FONT></P>
			</TD>
			<TD WIDTH=33>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">1s</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">(Y)</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">NAV</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">50</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">50</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=68>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD ROWSPAN=2 WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">1202.025</FONT></P>
			</TD>
			<TD WIDTH=43>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">L3-I</FONT></P>
			</TD>
			<TD WIDTH=19>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">20.46</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">I</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">?</FONT></P>
			</TD>
			<TD WIDTH=59>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">BPSK
				(10)</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">10,230</FONT></P>
			</TD>
			<TD WIDTH=34>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">5</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">10.23</FONT></P>
			</TD>
			<TD WIDTH=33>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">5ms</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">NAV</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">100</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">50</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">1/2</FONT></P>
			</TD>
			<TD ROWSPAN=2 WIDTH=68>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">GLONASS-K-</FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=43>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">L3-Q</FONT></P>
			</TD>
			<TD WIDTH=19>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">20.46</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">Q</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">?</FONT></P>
			</TD>
			<TD WIDTH=59>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">BPSK
				(10)</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">10,230</FONT></P>
			</TD>
			<TD WIDTH=34>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">10</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">10.23</FONT></P>
			</TD>
			<TD WIDTH=33>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">10ms</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
		</TR>
		<TR>
			<TD ROWSPAN=3 WIDTH=51 HEIGHT=3>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">Galileo</FONT><FONT SIZE=1 STYLE="font-size: 8pt">
				</FONT><SUP><FONT SIZE=1 STYLE="font-size: 8pt">[5]</FONT></SUP><SUP><FONT SIZE=1 STYLE="font-size: 8pt">
				</FONT></SUP>
				</P>
			</TD>
			<TD ROWSPAN=3 WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">1575.42</FONT></P>
			</TD>
			<TD WIDTH=43>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">E1-A</FONT></P>
			</TD>
			<TD WIDTH=19>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">35.805</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">Q</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">?</FONT></P>
			</TD>
			<TD WIDTH=59>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">BOC
				(15,2.5)</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">?</FONT></P>
			</TD>
			<TD WIDTH=34>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">?</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">2.5575</FONT></P>
			</TD>
			<TD WIDTH=33>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">?</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">Y</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">G/NAV</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">?</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">?</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">?</FONT></P>
			</TD>
			<TD WIDTH=68>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">PRS</FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=43>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">E1-B</FONT></P>
			</TD>
			<TD WIDTH=19>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">24.552</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">I</FONT></P>
			</TD>
			<TD ROWSPAN=2 WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-157.0</FONT></P>
			</TD>
			<TD WIDTH=59>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">CBOC
				(6,1,1/11)</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">4,092</FONT></P>
			</TD>
			<TD WIDTH=34>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">1.023</FONT></P>
			</TD>
			<TD WIDTH=33>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">4ms</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">I/NAV</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">250</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">125</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">1/2</FONT></P>
			</TD>
			<TD WIDTH=68>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">OS,
				SoL, CS</FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=43>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">E1-C</FONT></P>
			</TD>
			<TD WIDTH=19>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">24.552</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">Q</FONT></P>
			</TD>
			<TD WIDTH=59>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">CBOC
				(6,1,1/11)</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">4,092</FONT></P>
			</TD>
			<TD WIDTH=34>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">25</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">1.023</FONT></P>
			</TD>
			<TD WIDTH=33>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">100ms</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=68>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD ROWSPAN=8 WIDTH=51 HEIGHT=11>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">Galileo</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">1191.795</FONT></P>
			</TD>
			<TD WIDTH=43>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="margin-bottom: 0in; widows: 0; orphans: 0">
				<FONT SIZE=1 STYLE="font-size: 8pt">E5a+</FONT></P>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">E5b</FONT></P>
			</TD>
			<TD WIDTH=19>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">51.15</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">I</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-155.0</FONT></P>
			</TD>
			<TD WIDTH=59>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">8-PSK
				(10)</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">10,230</FONT></P>
			</TD>
			<TD WIDTH=34>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">100</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">10.23</FONT></P>
			</TD>
			<TD WIDTH=33>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">100ms</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=68>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">AltBOC</FONT></P>
			</TD>
		</TR>
		<TR>
			<TD ROWSPAN=2 WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">1176.45</FONT></P>
			</TD>
			<TD WIDTH=43>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">E5a-I</FONT></P>
			</TD>
			<TD WIDTH=19>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">20.46</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">I</FONT></P>
			</TD>
			<TD ROWSPAN=2 WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-155.0</FONT></P>
			</TD>
			<TD WIDTH=59>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">BPSK
				(10)</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">10,230</FONT></P>
			</TD>
			<TD WIDTH=34>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">20</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">10.23</FONT></P>
			</TD>
			<TD WIDTH=33>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">20ms</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">F/NAV</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">50</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">25</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">1/2</FONT></P>
			</TD>
			<TD WIDTH=68>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">OS,
				CS</FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=43>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">E5a-Q</FONT></P>
			</TD>
			<TD WIDTH=19>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">20.46</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">Q</FONT></P>
			</TD>
			<TD WIDTH=59>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">BPSK
				(10)</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">10,230</FONT></P>
			</TD>
			<TD WIDTH=34>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">100</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">10.23</FONT></P>
			</TD>
			<TD WIDTH=33>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">100ms</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=68>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD ROWSPAN=2 WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">1207.14</FONT></P>
			</TD>
			<TD WIDTH=43>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">E5b-I</FONT></P>
			</TD>
			<TD WIDTH=19>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">20.46</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">I</FONT></P>
			</TD>
			<TD ROWSPAN=2 WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-155.0</FONT></P>
			</TD>
			<TD WIDTH=59>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">BPSK
				(10)</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">10,230</FONT></P>
			</TD>
			<TD WIDTH=34>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">4</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">10.23</FONT></P>
			</TD>
			<TD WIDTH=33>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">4ms</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">I/NAV</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">250</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">125</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">1/2</FONT></P>
			</TD>
			<TD WIDTH=68>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">OS,
				SoL, CS</FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=43>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">E5b-Q</FONT></P>
			</TD>
			<TD WIDTH=19>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">20.46</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">Q</FONT></P>
			</TD>
			<TD WIDTH=59>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">BPSK
				(10)</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">10,230</FONT></P>
			</TD>
			<TD WIDTH=34>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">100</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">10.23</FONT></P>
			</TD>
			<TD WIDTH=33>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">100ms</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=68>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD ROWSPAN=3 WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">1278.75</FONT></P>
			</TD>
			<TD WIDTH=43>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">E6-A</FONT></P>
			</TD>
			<TD WIDTH=19>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">?</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">Q</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">?</FONT></P>
			</TD>
			<TD WIDTH=59>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">BOC
				(10,5)</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">?</FONT></P>
			</TD>
			<TD WIDTH=34>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">?</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">5.115</FONT></P>
			</TD>
			<TD WIDTH=33>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">?</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">Y</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">G/NAV</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">?</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">?</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">?</FONT></P>
			</TD>
			<TD WIDTH=68>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">PRS</FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=43>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">E6-B</FONT></P>
			</TD>
			<TD WIDTH=19>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">40.92</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">I</FONT></P>
			</TD>
			<TD ROWSPAN=2 WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-155.0</FONT></P>
			</TD>
			<TD WIDTH=59>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">BPSK
				(5)</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">5,115</FONT></P>
			</TD>
			<TD WIDTH=34>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">5.115</FONT></P>
			</TD>
			<TD WIDTH=33>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">1ms</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">Y</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">C/NAV</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">1,000</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">?</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">?</FONT></P>
			</TD>
			<TD WIDTH=68>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">CS</FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=43>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">E6-C</FONT></P>
			</TD>
			<TD WIDTH=19>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">40.92</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">I</FONT></P>
			</TD>
			<TD WIDTH=59>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">BPSK
				(5)</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">5,115</FONT></P>
			</TD>
			<TD WIDTH=34>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">100</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">5.115</FONT></P>
			</TD>
			<TD WIDTH=33>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">100ms</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">Y</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=68>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD ROWSPAN=10 WIDTH=51 HEIGHT=3>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">QZSS</FONT><FONT SIZE=1 STYLE="font-size: 8pt">
				</FONT><SUP><FONT SIZE=1 STYLE="font-size: 8pt">[6]</FONT></SUP><SUP><FONT SIZE=1 STYLE="font-size: 8pt">
				</FONT></SUP>
				</P>
			</TD>
			<TD ROWSPAN=4 WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">1575.42</FONT></P>
			</TD>
			<TD WIDTH=43>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">L1C/A</FONT></P>
			</TD>
			<TD WIDTH=19>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">2.046</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">Q</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-158.5</FONT></P>
			</TD>
			<TD WIDTH=59>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">BPSK
				(1)</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">1,023</FONT></P>
			</TD>
			<TD WIDTH=34>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">1.023</FONT></P>
			</TD>
			<TD WIDTH=33>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">1ms</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">NAV</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">50</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">50</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=68>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=43>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">L1C-D</FONT></P>
			</TD>
			<TD WIDTH=19>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">4.096</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">I</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-163.0</FONT></P>
			</TD>
			<TD WIDTH=59>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">BOC
				(1,1)</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">10,230</FONT></P>
			</TD>
			<TD WIDTH=34>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">1.023</FONT></P>
			</TD>
			<TD WIDTH=33>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">10ms</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">CNAV-2</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">100</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">50</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">1/2</FONT></P>
			</TD>
			<TD WIDTH=68>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=43>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">L1C-P</FONT></P>
			</TD>
			<TD WIDTH=19>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">4.096</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">Q</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-158.25</FONT></P>
			</TD>
			<TD WIDTH=59>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">BOC
				(1,1)</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">10.23</FONT></P>
			</TD>
			<TD WIDTH=34>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">1,800</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">1.023</FONT></P>
			</TD>
			<TD WIDTH=33>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">18s</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=68>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=43>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">L1-SAIF</FONT></P>
			</TD>
			<TD WIDTH=19>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">2.046</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">I</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-161.0</FONT></P>
			</TD>
			<TD WIDTH=59>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">BPSK
				(1)</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">1,023</FONT></P>
			</TD>
			<TD WIDTH=34>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">1.023</FONT></P>
			</TD>
			<TD WIDTH=33>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">1ms</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">L1-SAIF</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">500</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">250</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">1/2</FONT></P>
			</TD>
			<TD WIDTH=68>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD ROWSPAN=2 WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">1227.6</FONT></P>
			</TD>
			<TD ROWSPAN=2 WIDTH=43>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">L2C</FONT></P>
			</TD>
			<TD ROWSPAN=2 WIDTH=19>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">2.046</FONT></P>
			</TD>
			<TD ROWSPAN=2 WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">I</FONT></P>
			</TD>
			<TD ROWSPAN=2 WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-160.0</FONT></P>
			</TD>
			<TD ROWSPAN=2 WIDTH=59>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">BPSK
				(1)</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">10,230</FONT></P>
			</TD>
			<TD WIDTH=34>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">0.5115</FONT></P>
			</TD>
			<TD WIDTH=33>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">20ms</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">CNAV</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">50</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">50</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">1/2</FONT></P>
			</TD>
			<TD ROWSPAN=2 WIDTH=68>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">chip-by-chip
				time mux</FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">767,250</FONT></P>
			</TD>
			<TD WIDTH=34>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">0.5115</FONT></P>
			</TD>
			<TD WIDTH=33>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">1.5s</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
		</TR>
		<TR>
			<TD ROWSPAN=2 WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">1176.45</FONT></P>
			</TD>
			<TD WIDTH=43>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">L5-I</FONT></P>
			</TD>
			<TD WIDTH=19>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">20.46</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">I</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-157.9</FONT></P>
			</TD>
			<TD WIDTH=59>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">BPSK
				(10)</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">10,230</FONT></P>
			</TD>
			<TD WIDTH=34>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">10</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">10.23</FONT></P>
			</TD>
			<TD WIDTH=33>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">10ms</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">CNAV</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">50</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">25</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">1/2</FONT></P>
			</TD>
			<TD WIDTH=68>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=43>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">L5-Q</FONT></P>
			</TD>
			<TD WIDTH=19>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">20.46</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">Q</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-157.9</FONT></P>
			</TD>
			<TD WIDTH=59>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">BPSK
				(10)</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">10,230</FONT></P>
			</TD>
			<TD WIDTH=34>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">20</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">10.23</FONT></P>
			</TD>
			<TD WIDTH=33>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">20ms</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=68>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD ROWSPAN=2 WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">1278.75</FONT></P>
			</TD>
			<TD ROWSPAN=2 WIDTH=43>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">LEX</FONT></P>
			</TD>
			<TD ROWSPAN=2 WIDTH=19>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">42.0</FONT></P>
			</TD>
			<TD ROWSPAN=2 WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">I</FONT></P>
			</TD>
			<TD ROWSPAN=2 WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-155.7</FONT></P>
			</TD>
			<TD ROWSPAN=2 WIDTH=59>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">BPSK
				(5)</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">10,230</FONT></P>
			</TD>
			<TD WIDTH=34>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">2.5575</FONT></P>
			</TD>
			<TD WIDTH=33>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">4ms</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">LEX</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">2,000</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">1,744</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">RS</FONT></P>
			</TD>
			<TD ROWSPAN=2 WIDTH=68>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">chip-by-chip
				time mux</FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">1,048,575</FONT></P>
			</TD>
			<TD WIDTH=34>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">2.5575</FONT></P>
			</TD>
			<TD WIDTH=33>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">410ms</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
		</TR>
		<TR>
			<TD ROWSPAN=7 WIDTH=51 HEIGHT=3>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">BeiDou
				</FONT><SUP><FONT SIZE=1 STYLE="font-size: 8pt">[7]</FONT></SUP></P>
			</TD>
			<TD ROWSPAN=3 WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">1561.098</FONT></P>
			</TD>
			<TD ROWSPAN=3 WIDTH=43>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">B1</FONT></P>
			</TD>
			<TD ROWSPAN=3 WIDTH=19>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">4.092</FONT></P>
			</TD>
			<TD ROWSPAN=2 WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">Q</FONT></P>
			</TD>
			<TD ROWSPAN=3 WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-163.0</FONT></P>
			</TD>
			<TD ROWSPAN=3 WIDTH=59>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">QPSK
				(2)</FONT></P>
			</TD>
			<TD ROWSPAN=2 WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">2,046</FONT></P>
			</TD>
			<TD WIDTH=34>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">20</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">2.046</FONT></P>
			</TD>
			<TD WIDTH=33>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">20ms</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">D1-NAV</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">50</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">50</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">BCH</FONT></P>
			</TD>
			<TD WIDTH=68>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">IGSO,
				MEO</FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=34>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">2.046</FONT></P>
			</TD>
			<TD WIDTH=33>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">1ms</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">D2-NAV</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">500</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">500</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">BCH</FONT></P>
			</TD>
			<TD WIDTH=68>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">GEO</FONT></P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">I</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">2,046</FONT></P>
			</TD>
			<TD WIDTH=34>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">2.046</FONT></P>
			</TD>
			<TD WIDTH=33>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">&gt;0.4s</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=68>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD ROWSPAN=2 WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">1207.14</FONT></P>
			</TD>
			<TD ROWSPAN=2 WIDTH=43>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">B2</FONT></P>
			</TD>
			<TD ROWSPAN=2 WIDTH=19>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">24.0</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">Q</FONT></P>
			</TD>
			<TD ROWSPAN=2 WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">?</FONT></P>
			</TD>
			<TD ROWSPAN=2 WIDTH=59>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">QPSK
				(10)</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">2,046</FONT></P>
			</TD>
			<TD WIDTH=34>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">20</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">2.046</FONT></P>
			</TD>
			<TD WIDTH=33>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">20ms</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">?</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">?</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">?</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">?</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">?</FONT></P>
			</TD>
			<TD WIDTH=68>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">I</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">10,230</FONT></P>
			</TD>
			<TD WIDTH=34>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">10.23</FONT></P>
			</TD>
			<TD WIDTH=33>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">&gt;0.16s</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=68>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD ROWSPAN=2 WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">1268.52</FONT></P>
			</TD>
			<TD ROWSPAN=2 WIDTH=43>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">B3</FONT></P>
			</TD>
			<TD ROWSPAN=2 WIDTH=19>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">24.0</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">Q</FONT></P>
			</TD>
			<TD ROWSPAN=2 WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">?</FONT></P>
			</TD>
			<TD ROWSPAN=2 WIDTH=59>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">QPSK
				(10)</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">10,230</FONT></P>
			</TD>
			<TD WIDTH=34>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">20</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">10.23</FONT></P>
			</TD>
			<TD WIDTH=33>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">20ms</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">?</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">?</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">?</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">?</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">?</FONT></P>
			</TD>
			<TD WIDTH=68>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">I</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">10,230</FONT></P>
			</TD>
			<TD WIDTH=34>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">10.23</FONT></P>
			</TD>
			<TD WIDTH=33>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">&gt;0.16s</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=68>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD ROWSPAN=2 WIDTH=51 HEIGHT=2>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">SBAS</FONT><FONT SIZE=1 STYLE="font-size: 8pt">
				</FONT><SUP><FONT SIZE=1 STYLE="font-size: 8pt">[8]</FONT></SUP></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">1575.42</FONT></P>
			</TD>
			<TD WIDTH=43>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">L1</FONT></P>
			</TD>
			<TD WIDTH=19>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">2.046</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">I</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-161.0</FONT></P>
			</TD>
			<TD WIDTH=59>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">BPSK
				(1)</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">1,023</FONT></P>
			</TD>
			<TD WIDTH=34>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">1.023</FONT></P>
			</TD>
			<TD WIDTH=33>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">1ms</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">SBAS</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">500</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">250</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">1/2</FONT></P>
			</TD>
			<TD WIDTH=68>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><BR>
				</P>
			</TD>
		</TR>
		<TR>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">1176.45</FONT></P>
			</TD>
			<TD WIDTH=43>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">L5</FONT></P>
			</TD>
			<TD WIDTH=19>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">20.46</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">I</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">?</FONT></P>
			</TD>
			<TD WIDTH=59>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">BPSK
				(10)</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">10,230</FONT></P>
			</TD>
			<TD WIDTH=34>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=39>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">10.23</FONT></P>
			</TD>
			<TD WIDTH=33>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">10ms</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">-</FONT></P>
			</TD>
			<TD WIDTH=45>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">SBAS</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">500</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">250</FONT></P>
			</TD>
			<TD WIDTH=27>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">1/2</FONT></P>
			</TD>
			<TD WIDTH=68>
				<P CLASS="western" ALIGN=JUSTIFY STYLE="widows: 0; orphans: 0"><FONT SIZE=1 STYLE="font-size: 8pt">WAAS</FONT></P>
			</TD>
		</TR>
	</TBODY>
</TABLE>
<P STYLE="margin-bottom: 0in"><FONT SIZE=1 STYLE="font-size: 8pt">K=
-7,...,+6, ENC: encryption, FEC: forward error correction, 1/2: 1/2
convolutional code, RS: Reed Solomon code, BCH: BCH code and
interleave</FONT></P>
<H1 CLASS="western" STYLE="page-break-before: always"><A NAME="__RefHeading__24463_755379278"></A><A NAME="_Toc352540096"></A>
References</H1>
<P CLASS="western" STYLE="margin-left: 0.29in; margin-bottom: 0in"><BR>
</P>
<OL>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">	IS-GPS-200F,
	Navstar GPS Space Segment/Navigation User Interfaces, September 21,
	2011</P>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">	IS-GPS-750A, 
	Navstar GPS Space Segment/User Segment L5 Interfaces, June 8, 2010</P>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">	IS-GPS-800A,
	Navstar GPS Space Segment/User Segment L1C Interfaces, June 8, 2010</P>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">	Global Navigation
	Satellite System GLONASS, Interface Control Document Navigational
	radiosignal In bands L1, L2, (Edition 5.1), 2008</P>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">	European GNSS
	(Galileo) Open Service Signal In Space Interface Control Document,
	Issue 1, February, 2010</P>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">	Quasi-Zenith
	Satellite System Navigation Service Interface Control Specification
	for QZSS (IS-QZSS) V1.4, Japan Aerospace Exploration Agency,
	February, 2012</P>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">	BeiDou navigation
	satellite system signal in space interface control document open
	service signal B1I (version 1.0), China Satellite Navigation office,
	December 2012</P>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">	RTCA/DO-229C,
	Minimum operational performanc standards for global positioning
	system/wide area augmentation system airborne equipment, RTCA inc,
	November 28, 2001</P>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">	W. Gurtner, RINEX
	The Receiver Independent Exchange Format Version 2.10, December 10,
	2007</P>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">	W. Gurtner and L.
	Estey, RINEX The Receiver Independent Exchange Format Version 2.11,
	December 10, 2007</P>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">	W. Gurtner and L.
	Estey, RINEX The Receiver Independent Exchange Format Version 2.12,
	June 23, 2009</P>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">	W. Gurtner and L.
	Estey, RINEX The Receiver Independent Exchange Format Version 3.00,
	November 28, 2007</P>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">	W. Gurtner and L.
	Estey, RINEX The Receiver Independent Exchange Format Version 3.01,
	June 22, 2009</P>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">	RINEX The
	Receiver Independent Exchange Format Version 3.02, International
	GNSS Service (IGS), RINEX Working Group and Radio Technical
	Commission for Maritime Services Special Committee 104 
	(RTCM-SC104), December 10, 2012</P>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">	J. Ray and W.
	Gurtner, RINEX extensions to handle clock information version 3.02,
	September 2, 2010</P>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">	RTCM Recommended
	Standards for Differential GNSS (Global Navigation Satellite
	Systems) Service version 2.3, August 20, 2001</P>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">	RTCM Standard
	10403.1 - Amendment 5, Differential GNSS (Global Navigation
	Satellite Systems) Services - version 3, July 1, 2011</P>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">	RTCM Standard
	10403.2, Differential GNSS (Global Navigation Satellite Systems)
	Services - version 3, February 1, 2013</P>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">	UNAVCO, BINEX:
	Binary exchange format (http://binex.unavco.org/binex.html)</P>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">	RTCM Recommended
	Standards for Networked Transport of RTCM via Internet Protocol
	(Ntrip), version 1.0, September 30, 2004</P>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">	NMEA0183,
	Standard for Interfacing Marine Electronic Devices, version 4.10,
	June, 2012</P>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">	S. Hilla, The
	extended standard product 3 orbit format (SP3-c), August 17, 2010</P>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">	M. Rothacher, R.
	Schmid, ANTEX: The Antenna Exchange Format Version 1.4, September
	15, 2010</P>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">	S. Schear, W.
	Gurtner and J. Feltens, IONEX: The IONosphere Map EXchange Format
	Version 1, February 25, 1998</P>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">	National Geodetic
	Survey- Antenna calibrations (http://www.ngs.noaa.gov/ANTCAL)</P>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">	ESA, EGNOS
	Message Server (EMS) User Interface Document, November 4, 2005</P>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">	NovAtel
	(http://www.novatel.com)</P>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">	Hemisphere GPS
	(http://www.hemispheregps.com)</P>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">	u-blox
	(http://www.u-blox.com)</P>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">	SkyTraq
	(http://www.skytraq.com.tw)</P>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">	JAVAD GNSS
	(http://www.javad.com)</P>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">	Furuno
	(http://www.furunocom)</P>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">	NVS Technologies
	AG (http://www.nvs-gnss.com)</P>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">	Google Earth
	(http://www.google.com/earth)</P>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">	Microsoft Windows
	(http://windows.microsoft.com)</P>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">	LAPACK - Linear
	Algebra PACKage (http://www.netlib.org/lapack)</P>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">	Intel (R) Math
	Kernel Library (Intel (R) MKL)
	(http://software.intel.com/en-us/intel-mkl)</P>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">	Embarcadero
	Technologies (http://www.embarcaadero.com)</P>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">	Ubuntu
	(http://www.ubuntu.com)</P>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">	The BSD 2-Clause
	License (http://opensource.org/licenses/BSD-2-Clause)</P>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">	NovAtel,
	OM-20000094 Rev6 OEMV Family Firmware Reference Manual, 2008</P>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">	NovAtel,
	OM-20000129 Rev2 OEM6 Family Firmware Reference Manual, 2011</P>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">	NovAtel,
	OM-20000053 Rev2 MiLLennium GPS Card Software Versions 4.503 and
	4.52 Command Descriptions Manual, 2001</P>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">	ublox-AG,
	GPS.G3-X-03002-D, ANTARIS Positioning Engine NMEA and UBX Protocol
	Specification, Version 5.00, 2003</P>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">	NovAtel,
	OM-20000086 Superstar II Firmware Reference Manual, 2005</P>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">	Hemisphere GPS,
	Crescent Integrator's Manual, December, 2005</P>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">	Hemisphere GPS,
	GPS Technical Reference, Part No. 875-0175-000, Rev.D1, 2008</P>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">	Skytraq,
	Application Note AN0023 Binary Message of SkyTraq Venus 6  GPS
	Receiver, ver 1.4.8, August 21, 2008</P>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">	Skytraq,
	Application Note AN0024 Raw Measurement Binary Message Extension of
	SkyTraq Venus 6 GPS Receiver, ver. 0.5, October 9, 2009</P>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">	Furuno, SBAS/GPS
	receiver type GW-10 III manual, July 2004</P>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">	Javad GNSS, GREIS
	GNSS Receiver External Interface Specification, Reflects Firmware
	Version 3.2.0, July 22, 2010</P>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">	Javad navigation
	systems, GPS Receiver Interface Language (GRIL) Reference Guide Rev
	2.2, Reflects Firmware Version 2.6.0</P>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">	Javad GNSS, User
	visible changes in the firmware version 3.4.0 since version 3.3.x
	(NEWS_3_4_0.txt)</P>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">	Javad GNSS, GREIS
	GNSS Receiver External Interface Specification, Reflects Firmware
	Version 3.4.6, October 9, 2012</P>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">	Description of
	BINR messages which is used by RC program for RINEX files
	accumulation, NVS</P>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">	NVS Technologies
	AG, GLONASS/GPS/Galileo/Compass/SBAS NV08C receiver series BINR
	Interface Protocol Specification, ver. 1.3, August, 2012</P>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">	The GZIP home
	page (http://www.gzip.org)</P>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">	Download page for
	the RNXCMP software (http://terras.gsi.go.jp/ja/crx2rnx.html)</P>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">	GNU General
	Public License version 3, June 29, 2007
	(http://www.gnu.org/licenses/gpl-3.0.en.html)</P>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">	Japan Aerospace
	Exploration Agency, RINEX ver2-based QZSS Extension (Version 1.00),
	December 17, 2010</P>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">	Japan Aerospace
	Exploration Agency, RINEX ver3-base QZSS Extension (Version 1.00)</P>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">	[IGSMAIL-1943] AC
	Coordinator, New IGS ERP Format (version 2), July 10, 1998</P>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">	Ocean Tide
	Loading Provider (http://holt.oso.chalmers.se/loading)</P>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">	P. J. G.
	Teunissen, A. Kleusberg (Eds.), GPS for Geodesy, 2nd edition,
	Springer, 1998</P>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">	A. Gelb (eds.),
	Applied Optimal Estimation, The M. I. T. Press, 1974</P>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">	P. J. G.
	Teunissen, The least-square ambiguity decorrelation adjustment: a
	method for fast GPS ambiguity estimation, J. Geodesy, vol.70, 1995</P>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">	X.-W. Chang, X.
	Yang, and T. Zhou, MLAMBDA: A modified LAMBDA method for integer
	least-squares estimation, J. Geodesy, vol.79, 2005</P>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">	J. Kouba, A guide
	to using International GNSS Service (IGS) products, May 2009</P>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">	D. W. Marquardt,
	An Algorithm for Least-Square Estimation for Nonlinear Parameters,
	Journal of the Society for Industrial and Applied Mathematics, 1963</P>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">	A. E. Niell,
	Global mapping functions for the atmosphere delay at radio
	wavelengths, Journal of geophysical research, 1996</P>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">	J. Boehm, A.
	Niell, P. Tregoning and H. Shuh, Global Mapping Function (GMF): A
	new empirical mapping function base on numerical weather model data,
	Geophysical Research Letters, 33, L07304, 2006</P>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">	BIPM Bureau
	International des Poid et Mesures (http://www.bipm.org)</P>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">	D. D. McCarthy,
	IERS Technical Note 21, IERS Conventions 1996, July 1996</P>
	<LI><P CLASS="western" STYLE="margin-bottom: 0in">	G.Petit and
	B.Luzum (eds.), IERS Technical Note No.36, IERS Conventions (2010),
	2010</P>
</OL>
<DIV TYPE=FOOTER>
	<P CLASS="western" ALIGN=CENTER STYLE="margin-top: 0.35in; margin-bottom: 0in">
	<SPACER TYPE=BLOCK ALIGN=LEFT WIDTH=1 HEIGHT=2><FONT COLOR="#808080">Copyright
	(C) 2007-2013, T. Takasu. All rights reserved.</FONT></P>
	<P CLASS="western" ALIGN=CENTER STYLE="margin-bottom: 0in"><BR>
	</P>
	<P CLASS="western" ALIGN=CENTER STYLE="margin-bottom: 0in"><SDFIELD TYPE=PAGE SUBTYPE=RANDOM FORMAT=PAGE>1</SDFIELD></P>
	<P STYLE="margin-bottom: 0in"><BR>
	</P>
</DIV>
</BODY>
</HTML>


