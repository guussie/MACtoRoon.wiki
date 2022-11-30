Welcome to the MACtoRoon wiki!

This Wiki describes a method to stream music from a Mac to an audio device that can render audio streams.

The ultimate objective is to stream from a Mac to Roon and use Roon to stream to the Roon audio renderers.

### Streaming audio from the Mac

First you need to install a virtual audio device with Soundflower.

[Soundflower](https://github.com/mattingalls/Soundflower)

You will need to set Soundflower(2ch) as your sound output device. You can also create a 


This can easily be done with an App available from the Mac App Store: Stream Server

[Stream Server](https://apps.apple.com/be/app/stream-server/id1483839735?mt=12)

### Streaming to MinimServer and stream through MinimStreamer

Install MinimServer on your NAS device:

[MinimServer](http://www.minimserver.com)

You will need a license to install the optional MinimStreamer package.

On the NAS drive that you have specified for MinimServer, create an m3u file as follows:

 sudo nano iMac.m3u
 
 #EXTM3U
 #EXTINF:-1,[iMac;mp3] iMac 
 http://www.xxx.yyy.zzz:8000/stream.mp3

www.xxx.yyy.zzz is the IP address of the Mac machine from where you want to stream.

Your stream will be advertises as iMac, in this case, but you can change that.


