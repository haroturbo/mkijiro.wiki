<p>
NITEPR互換のMKULTRAのバグ修正と改造,そーすだけなので要こんぱいらー<br>
http://ijiro.daiwa-hotcom.com/data/plugin.html ビルド方法<br>
BUG FIX&MODFICATION,lastest version,please build by yourself<br>
http://ijiro.daiwa-hotcom.com/data/plugin_e.html HOWTO<br>
#MKIJRO(BSD)<br>
<img src="http://img227.imageshack.us/img227/2034/201006181155200o.jpg"><br>
<img src="http://img264.imageshack.us/img264/3254/201011132340410.jpg"><br>
<img src="http://img232.imageshack.us/img232/1264/201011222037280.png"><br>
<img src="http://img163.imageshack.us/img163/8623/201011222039020.png"><br>
<img src="http://img98.imageshack.us/img98/9638/201011241915110.png"><br>
<img src="http://img339.imageshack.us/img339/4241/201011250022300.png"><br>
<img src="http://img413.imageshack.us/img413/8649/201011250023110.png"><br>
<img src="http://i.imgur.com/Ev59W.png"><br>
http://www.youtube.com/watch?v=BpZBHwknBp8 15Hzdefault<br>
http://www.youtube.com/watch?v=7id2opaO0qo branch jumper+1line<br>
http://www.youtube.com/watch?v=fBkJTYJ1PAI fixed searcher,still buggy<br>
http://www.youtube.com/watch?v=TGo56b_7qq4 vfpu ported from prxtool,multi jumper+loggger<br>
http://www.youtube.com/watch?v=2G1wlpJ1ymY resultjumper<br>
#NPRMOD<br>
<img src="http://i.imgur.com/PxBHn.png"><br>
<p>
ORIGINAL REDHATE(COLDFUSION),Sanik<br>
MODDED BY HAROTURBO
<p>
What's deferrent(details:see changelog,ESPECIALLY　NOTHING NEW)<br>
support more opcode(fpu,vfpu) from PRXTOOL<br>
fix sevaral freeze problem<br>
HOMEBREW/POPS support<br>
load/saving cheat speed much faster<br>
added ASMCONVETOR,SERILA/ADD/BOOLEAN/POINTER+OPTION/FREECHEATMULTIPOINTER.support to  porting most cwc code to asm code for niteprs user.needless to say,MUST NEED HOOK(visti onehitgamer,there are good guide)+STACPOINTER to backup registor(ijiroCV used t0-t9 registor)<br>
http://ijiro.daiwa-hotcom.com/data/CWC2IJIRO.html
<p>
DEVTOOL;<br>
WINDOWS XP,MinimalistPSP+cmdhere+psplink-rambreakmod+tortoisesvn<br>
UBUNTU,psptoolchain+RabitVCS(subversion)+psplink
<p>
--------------------------------------------------------------------
#MKVIPS(GPL)<br>
<img src="http://i.imgur.com/aNnBG.png"><br>
PSP MIPS R4000,easy assembler.support vfpus,label etc...maybe make easy TEMPAR/CMFUSION ENCRYPT SUBRUTIN CODE<br>
<a href="http://ijiro.daiwa-hotcom.com/data/mkvips.html#a">SUPPORT OPCODES</a><br>
//sepcial insert<br>
.string000 "string" #convert string to codes,000=M$codepage can be used,sjis(932),euc(51932),utf16(1200),utf8(65001)<br>
setpc 0x(address) #change current program counter<br>
upper_LBL #label upper16bit<br>
lower_LBL #label lower16bit<br>
supper_LBL #signed label upper16bit,should be +1 if label lower 16bit is negative.<br>
<p>
--------------------------------------------------------------------
#CMFUSION EUCMOD(GPL)<br>
<img src="http://i.imgur.com/1RvNe.jpg"><br>
<a href="http://imgur.com/2w1LZ"><img src="http://i.imgur.com/2w1LZ.png" alt="" title="Hosted by imgur.com" /></a><br>
<a href="http://imgur.com/iJit9"><img src="http://i.imgur.com/iJit9.png" title="Hosted by imgur.com" alt="" /></a><br>
cheatmasterfusion japanese encoding (shift-jis/shift-jis2004/euc-jp/euc-jis-2004) support version.<br>
make font tool(12x12 compressed raster) is bdx2font2x,make utf8converttable tool is mktable(scedread is crazy switching sjis/utf8 encoding at randam...)
<p>
---------------------------------------------------------------------
#CDEMOD(GPL)<br>
<img src="http://i.imgur.com/grFPq.png" /><br>
modded version,pasky's cwcdatabaseeditor.UI JAP only<br>
http://code.google.com/p/cwcheatdb/ pasky's original site<br>
http://ijiro.daiwa-hotcom.com/data/IJIRO/CDEMOD/bin/Release/index.html howto(jap)<br>
http://www.youtube.com/watch?v=jSMPzXyGe6c&feature=player_embedded video guide(jap)<br>
<p>
-------------------------------------------------------------------
#RAWISOMANGER(GPL)<br>
<img src="http://i.imgur.com/X8D8h.png"><br>
rawimagemanger,iso/pbp management tool
<p>
-------------------------------------------------------------------
#PROCFW JAPANESE RECOVRY+SATTLITE(GPL)<br>
<img src="http://i.imgur.com/gPI1Y.jpg"><br>
diff src for procfw,multi-byte string japanese SJIS/EUC-JP translations.enhaunced with exteanal fontx2(old days good bitmap(raster) fonts)
<p>
LINK;<br>
GITMILLORSRC<br>
https://github.com/haroturbo/<br>
AIOLAB(ORG MK SRCCODE)<br>
http://aiolab.com/forum/forum.php<br>
CMFUSION_SRC<br>
koro.3322.org:8081/punbb12/viewforum.php?id=1<br>
MinimalistPSPSDK<br>
http://minpspw.sourceforge.net/<br>
CMDHERE<br>
http://www.commandline.co.uk/cmdhere/index.html<br>
PSPLINK(ORG PSPSDK,MODDED BY CMFUSION AUTHOR,SUPPORT RAMBREAK<br>
http://ps2dev.org/<br>
http://www.mediafire.com?sharekey=7f16f54968c3aaecd41644271fb54c6c1da59e1a751b9939f0a154af670496da<br>
TORTOISESVN<br>
http://tortoisesvn.tigris.org/<br>
TORTOISEGIT<br>
http://tortoisegit.tigris.org/<br>
RabitVCS<br>
http://www.rabbitvcs.org/<br>
WGET<br>
http://gnuwin32.sourceforge.net/packages/wget.htm<br>
ChromeBrowser(ijiroCVdebugging)<br>
http://www.google.co.jp/chrome?hl=ja&brand=CHMI<br>
MS VisualStudio2010VBEE
http://www.microsoft.com/japan/msdn/vstudio/express/