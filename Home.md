import base64

def tob64Str(imageFile):
    f=open(imageFile,'rb')
    ret=base64.b64encode(f.read())
    f.close()
    return ret

def decodeFile(filename):
    f_a=filename.split('\\')
    pname=f_a[-1]
    di=pname.find('.png')
    pname=pname[0:di]
    return pname.split('_')

class imgobj():
    def __init__(self,filename):
        self.images=[]
        f=open(filename)
        self.f_str=f.read()
        f.close()
        f_array=self.f_str.split('\n')
        for img in f_array:
            self.images.append(decodeFile(img))
    def 
