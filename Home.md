import wx
import time
class MyFrame(wx.Frame):
    def __init__(self):
        wx.Frame.__init__(self,None,-1,"xia's Chat",size=(520,480))
        panel = wx.Panel(self)
        albelAll = wx.StaticText(panel,-1,"聊天记录",
                                 )
        
        self.textAll = wx.TextCtrl(panel,-1,
                                   size=(480,200),
                                   style=wx.TE_MULTILINE | wx.TE_READONLY
                                   )
        
        albelIn = wx.StaticText(panel,-1,"I Say",
                                 pos=(240,250))
        
        self.textIn = wx.TextCtrl(panel,-1,
                                   size=(480,100),
                                   style=wx.TE_MULTILINE)
        self.btnSent = wx.Button(panel,-1,'发送',size=(75,25))
        self.btnClear = wx.Button(panel,-1,'清除',size=(75,25))

        self.Bind(wx.EVT_BUTTON,self.OnButtonSent,self.btnSent)
        self.Bind(wx.EVT_BUTTON,self.OnButtonClear,self.btnClear)

        btnSizer = wx.BoxSizer()
        btnSizer.Add(self.btnSent,proportion=0)
        btnSizer.Add(self.btnClear,proportion=0)

        mainSizer = wx.BoxSizer(wx.VERTICAL)
        mainSizer.Add(albelAll,proportion=0,flag=wx.ALIGN_CENTER)
        mainSizer.Add(self.textAll,proportion=1,flag=wx.EXPAND)
        mainSizer.Add(albelIn,proportion=0,flag=wx.ALIGN_CENTER)
        mainSizer.Add(self.textIn,proportion=0,flag=wx.EXPAND)
        mainSizer.Add(btnSizer,proportion=0,flag=wx.ALIGN_CENTER)

        panel.SetSizer(mainSizer)
        
                      
    def OnButtonSent(self,event):
        userinput = self.textIn.GetValue()
        self.textIn.Clear()
        now = time.ctime()
        inmsg = 'You (%s): \n%s \n' % (now,userinput)
        self.textAll.AppendText(inmsg)
        #self.textAll.SetValue(userinput)
    def OnButtonClear(self,event):
        self.textIn.Clear()
        

app = wx.App()
frame = MyFrame()
frame.Show()
app.MainLoop()