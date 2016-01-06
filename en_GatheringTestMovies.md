Gathering Test Movies

Test movies are important material to test IkaLog scene recognition.
If you test IkaLog with 5min movie, it will take time. If you prepared 10 seconds movie, you can save much time to test.


Clip a scene with FFMPEG
> ffmpeg -i source_movie.mp4 -ss start_sec -t length_sec destination.mp4

Example)
> ffmpeg -i /Users/hasegaw/Downloads/Splatoon\ Playthrough\ Part\ 1.mp4 -ss 2028 -t 8 en_dekaline.mp4

Test)
Process the movie with IkaLog.