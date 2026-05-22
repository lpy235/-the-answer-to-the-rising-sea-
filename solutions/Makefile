LATEXMK = latexmk
LATEXMKFLAGS = -pdf -interaction=nonstopmode -halt-on-error

.PHONY: all complete part1 part2 part3 part4 part5 part6 check-part1 check-part2 check-part3 check-part4 check-part5 check-part6 clean

all: part1 part2 part3 part4 part5 part6

complete:
	cd complete && $(LATEXMK) $(LATEXMKFLAGS) complete-solutions.tex

part1:
	cd part1 && $(LATEXMK) $(LATEXMKFLAGS) part1-solutions.tex

part2:
	cd part2 && $(LATEXMK) $(LATEXMKFLAGS) part2-solutions.tex

part3:
	cd part3 && $(LATEXMK) $(LATEXMKFLAGS) part3-solutions.tex

part4:
	cd part4 && $(LATEXMK) $(LATEXMKFLAGS) part4-solutions.tex

part5:
	cd part5 && $(LATEXMK) $(LATEXMKFLAGS) part5-solutions.tex

part6:
	cd part6 && $(LATEXMK) $(LATEXMKFLAGS) part6-solutions.tex

check-part1:
	python3 scripts/check_exercises.py --part 1 --source ../rising_sea.txt --tex part1/part1-solutions.tex

check-part2:
	python3 scripts/check_exercises.py --part 2 --source ../rising_sea.txt --tex part2/part2-solutions.tex

check-part3:
	python3 scripts/check_exercises.py --part 3 --source ../rising_sea.txt --tex part3/part3-solutions.tex

check-part4:
	python3 scripts/check_exercises.py --part 4 --source ../rising_sea.txt --tex part4/part4-solutions.tex

check-part5:
	python3 scripts/check_exercises.py --part 5 --source ../rising_sea.txt --tex part5/part5-solutions.tex

check-part6:
	python3 scripts/check_exercises.py --part 6 --source ../rising_sea.txt --tex part6/part6-solutions.tex

clean:
	cd complete && $(LATEXMK) -C complete-solutions.tex
	cd part1 && $(LATEXMK) -C part1-solutions.tex
	cd part2 && $(LATEXMK) -C part2-solutions.tex
	cd part3 && $(LATEXMK) -C part3-solutions.tex
	cd part4 && $(LATEXMK) -C part4-solutions.tex
	cd part5 && $(LATEXMK) -C part5-solutions.tex
	cd part6 && $(LATEXMK) -C part6-solutions.tex
