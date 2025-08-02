# 🕵️ Root-Me Godot: 0-Protection Challenge  
---

## 🛠️ Hacker Essentials Checklist  
Before you start flexing your reverse-engineering muscles, make sure you have:  

1. 🕵️‍♂️ **gdretools**  
   _Because reversing Godot projects without it is like trying to hack with a potato._  
   [Download GRETools here](https://github.com/GDRETools/gdsdecomp/releases).  

2. 🖥️ **Virtual Machine (Kali Linux)**  
   _Because breaking stuff on your main OS is a rookie mistake._  

3. 🛰️ **MobaXterm**  
   _SSH into your VM like a boss._  

4. 🎧 **Playlist**  
   _Every hacker needs a soundtrack. [Here’s mine](https://music.youtube.com/playlist?list=PLsaTaTh7fDWEq_JMpTKHqwNzmM3tDFQFy&si=RsgwNSH1G1gUVFfa)._  

5. ⚡ **Caffeine**  
   _Sometime you just need your heartbeat to compete with the CPU's clock to understand whats going on_  

---

## 🎮 The Challenge: 0-Protection.exe  
So, we’ve got this program called `0_protection.exe`. Now, I don’t want to open it (not because I’m using Linux and can’t run it—what made you think that? Stop judging me).  

Lucky for us, `0-protection` == “no protection.” This is perfect. Let’s use **GRETools** to reverse it.  

After some quick reversing magic, we’ve got ourselves a folder full of the game’s code. Assuming “0-protection” means “no protection,” we’ll probably find the juicy bits written/calculated in one of the files.  

And, like expected, we hit the jackpot:  

```gdscript
extends Label

func _ready():
    var key = [119, 104, 52, 116, 52, 114, 51, 121, 48, 117, 100, 48, 49, 110, 103, 63]
    var enc = [32, 13, 88, 24, 20, 22, 92, 23, 85, 89, 68, 68, 89, 11, 71, 89, 27, 9, 83, 84, 93, 1, 57, 42, 83, 7, 13, 96, 69, 29, 86, 81, 52, 4, 7, 64, 70]
    
    text = ""
    for i in range(len(enc)):
        text += char(enc[i] ^ key[i % len(key)])
```

---

## 🧠 Breaking It Down  
Godot’s GDScript is basically Python’s younger sibling who’s trying to be cool.  

Here’s what’s happening:  
- We’ve got a list of “encrypted” characters (`enc`).  
- We’ve got a `key` to decrypt them.  
- The code loops through the encrypted list, XORs each character with the corresponding key (using `key[i % len(key)]`), and appends the result to `text`.  

---

## 🐍 Mega Hacker Python Skills  
Let’s flex our Python muscles and solve this in one line (okay, fine, a few lines):  

```python
key = [119, 104, 52, 116, 52, 114, 51, 121, 48, 117, 100, 48, 49, 110, 103, 63]
enc = [32, 13, 88, 24, 20, 22, 92, 23, 85, 89, 68, 68, 89, 11, 71, 89, 27, 9, 83, 84, 93, 1, 57, 42, 83, 7, 13, 96, 69, 29, 86, 81, 52, 4, 7, 64, 70]
text = ""
for i in range(len(enc)):
    text += chr(enc[i] ^ key[i % len(key)])
print(text)
```

Run this in your favorite Python interpreter (or IPython if you’re feeling fancy), and voilà:  

```
Well done, the flag is
ScriPts1nCl34r
```

---

## 🏆 The Flag  
The flag is: `ScriPts1nCl34r`.  

Enter that into the website, confirm your victory, and it’s time for a victory dance 💃🕺.  

---

## 🎉 Final Thoughts  
This challenge was fun, and a good way to introduce us to a Godot reversing ;)  

Until then, happy hacking! 🚀  