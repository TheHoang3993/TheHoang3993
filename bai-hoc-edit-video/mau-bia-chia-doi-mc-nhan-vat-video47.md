# Mẫu ảnh bìa "chia đôi": MC một bên, ảnh nội dung/nhân vật một bên (anh duyệt 23/11/2026, Video 47)
Từ Video 48 trở đi, bìa làm theo kiểu này khi bài có nhân vật hoặc ảnh nội dung. Chi tiết quy tắc nằm trong bai-hoc-edit-video-the-hoang-21-11-2026.md (mục "Ảnh bìa chia đôi").

Code mẫu (cover47h.py, PIL + numpy, khung 1080x1920). Cần cf_0.1.png (khung 0.1 s của clip 3: mắt mở, miệng khép) và ảnh nhân vật img/portrait.jpg. Thay chữ, số, tọa độ mắt theo từng video.

```python
from PIL import Image,ImageDraw,ImageFont,ImageFilter
import numpy as np
W,H=1080,1920
sp=Image.open('cf_0.1.png').convert('RGB')
s=max(W/sp.width,H/sp.height); sp=sp.resize((int(sp.width*s)+1,int(sp.height*s)+1),Image.LANCZOS)
x=(sp.width-W)//2; sp=sp.crop((x,0,x+W,H)).filter(ImageFilter.UnsharpMask(radius=2.4,percent=170,threshold=2)).filter(ImageFilter.UnsharpMask(radius=1.0,percent=60,threshold=1)).convert('RGBA')
NV=(7,12,34)
im=Image.new('RGBA',(W,H),NV+(255,))
gl=Image.new('RGBA',(W,H),(0,0,0,0));gd=ImageDraw.Draw(gl)
gd.ellipse([140,420,940,1400],fill=(40,70,150,120));gl=gl.filter(ImageFilter.GaussianBlur(140));im=Image.alpha_composite(im,gl)
PY0,PY1=500,1300;PH=PY1-PY0
def prep(src,box,x0,fadeL,fadeR):          # MC: cắt, đưa về cao 800, mờ dần mép phải/trên/dưới
    c=src.crop(box);w=int(c.width*PH/c.height);c=c.resize((w,PH),Image.LANCZOS).convert('RGBA')
    m=np.ones((PH,w),dtype=np.float32);xs=np.arange(w)
    if fadeL: m*=np.clip((xs-fadeL[0])/(fadeL[1]-fadeL[0]),0,1)[None,:]
    if fadeR: m*=np.clip((fadeR[1]-xs)/(fadeR[1]-fadeR[0]),0,1)[None,:]
    ys=np.arange(PH); m*=np.clip(ys/90,0,1)[:,None]*np.clip((PH-ys)/140,0,1)[:,None]
    c.putalpha(Image.fromarray((m*255).astype('uint8')))
    layer=Image.new('RGBA',(W,H),(0,0,0,0));layer.paste(c,(x0,PY0),c);return layer
L=prep(sp.convert('RGB'),(170,380,910,1340),-30,None,(430,640))   # mắt MC ở y~860
pi=Image.open('img/portrait.jpg').convert('RGB')                  # ảnh nhân vật
SCW=0.62                                                           # chỉnh để mặt nhân vật cỡ mặt MC
wi=pi.resize((int(pi.width*SCW),int(pi.height*SCW)),Image.LANCZOS).convert('RGBA')
ex=int(1000*SCW)            # 1000 = x tâm mặt trong ảnh gốc
x0=800-ex;y0=500            # tâm mặt nhân vật đặt ở x=800, mắt ngang mắt MC
cw=wi.width
m=np.ones((wi.height,cw),dtype=np.float32)
xs=np.arange(cw)+x0; m*=np.clip((xs-400)/170,0,1)[None,:]         # mờ dần mép trái
ys=np.arange(wi.height)+y0
m*=(np.clip((ys-520)/90,0,1)*np.clip((y0+wi.height-ys)/110,0,1))[:,None]
wi.putalpha(Image.fromarray((m*255).astype('uint8')))
R=Image.new('RGBA',(W,H),(0,0,0,0));R.paste(wi,(x0,y0),wi)
im=Image.alpha_composite(im,L);im=Image.alpha_composite(im,R)
dl=Image.new('RGBA',(W,H),(0,0,0,0));dd=ImageDraw.Draw(dl)
dd.polygon([(548,520),(566,520),(532,1290),(514,1290)],fill=(255,205,0,235))   # vạch vàng chéo giữa
im=Image.alpha_composite(im,dl)
g=Image.new('RGBA',(W,H),(0,0,0,0));d=ImageDraw.Draw(g)
for y in range(1180,H): d.line([(0,y),(W,y)],fill=NV+(int(255*min(1,(y-1180)/120)),))
im=Image.alpha_composite(im,g); d=ImageDraw.Draw(im)
B='/usr/share/fonts/truetype/dejavu/DejaVuSans-Bold.ttf'
def ctr(t,sz,y,fill,stroke=0,maxw=1000):
    f=ImageFont.truetype(B,sz)
    while f.getlength(t)>maxw: sz-=2; f=ImageFont.truetype(B,sz)
    d.text(((W-d.textlength(t,font=f))/2,y),t,font=f,fill=fill,stroke_width=stroke,stroke_fill=(0,0,0))
ctr('DÒNG VÀNG',96,300,(255,205,0),6,880)     # y=300
ctr('DÒNG TRẮNG',96,405,(255,255,255),6,880)  # y=405
d.rounded_rectangle([90,1290,990,1450],18,fill=(220,25,32))
ctr('DÒNG BĂNG ĐỎ 1',62,1306,(255,255,255),0,820)
ctr('DÒNG BĂNG ĐỎ 2',52,1382,(255,255,255),0,860)
im.convert('RGB').save('THEHOANG-VNN-cover.jpg',quality=93)
```
