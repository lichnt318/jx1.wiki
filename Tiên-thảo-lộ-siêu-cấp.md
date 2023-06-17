Bước 1: Nhân bản tiên thảo lộ ở file \setting\item\004\macgicscript.txt
![image](https://github.com/lichnt318/jx1/assets/84426320/9cca8b22-217c-4293-8d00-60dcaddbce23)
Đồng bộ cả client và server
Bước 2: 
Lấy nội dung ở file /home/jxser/server1/script/item/xiancaolu.lua:

``--ÌØÐ§ÏÉ²ÝÂ¶``
``--8Ð¡Ê±¾­ÑéË«±¶``
``IncludeLib("SETTING"); --ÔØÈëSETTING½Å±¾Ö¸Áî¿â``

``function main()``
``--	if (GetNpcExpRate() <= 100) then``
		``AddSkillState(440, 1, 1, 64800 * 8);``
``--	else``
``--		Say("ThËt ®¸ng tiÕc, t¹m thêi kh«ng sö dông ®­îc Tiªn Th¶o Lé ®Æc biÖt.", 0)``
``--		return 1;``
``--	end;``
``--	return 0;``
``end;``

Nhân bản skill Tiên thảo lộ ở : setting\skill.txt
![image](https://github.com/lichnt318/jx1/assets/84426320/b82dc171-073f-4d3b-b4b0-998ae1c1bdf3)
![image](https://github.com/lichnt318/jx1/assets/84426320/2288bd67-3417-4a6b-83b5-03a2afd01932)
![image](https://github.com/lichnt318/jx1/assets/84426320/4db1f80d-16b0-492a-a9b2-c4b3298bd849)
![image](https://github.com/lichnt318/jx1/assets/84426320/887d172a-91e5-4765-8efe-eb804d0f9e8e)

Bước 3 Sửa id ở file ở trên

![image](https://github.com/lichnt318/jx1/assets/84426320/9308e3d6-8253-466a-9859-9b51b4b6b9fe)
![image](https://github.com/lichnt318/jx1/assets/84426320/e6de4910-0190-4d35-b9a1-d5b298152bdc)



