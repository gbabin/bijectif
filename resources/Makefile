all: bijectif.ico

bijectif.ico: icon-256.png
	python -c " \
	    from PIL import Image; \
	    i256 = Image.open('icon-256.png'); \
	    i256.save('bijectif.ico', format='ICO') \
	"

icon-%.png: icon.svg
	magick -density 1000 -background transparent $< -resize $*x$* $@
