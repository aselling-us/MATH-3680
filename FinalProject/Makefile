MAIN  = main.tex
PDF   = $(MAIN:.tex=.pdf)
BUILD = build
VENV  = .venv

.PHONY: all setup open clean distclean FORCE


all: setup $(PDF)

setup: $(VENV)/.installed

$(VENV)/.installed: requirements.txt
	python3 -m venv $(VENV)
	$(VENV)/bin/pip install --upgrade pip
	$(VENV)/bin/pip install -r requirements.txt
	@touch $(VENV)/.installed

$(PDF): $(MAIN)
	mkdir -p $(BUILD)/mermaid
	TEXINPUTS=".:$(BUILD):" latexmk -pdf -g -shell-escape -interaction=nonstopmode -outdir=$(BUILD) $(MAIN)
	cp $(BUILD)/$(PDF) $(PDF)

open: all
	open -a Preview $(PDF)

clean:
	rm -rf $(BUILD)
	rm -f *.aux *.log *.out *.toc *.lof *.lot *.fls *.fdb_latex_mk *.synctex.gz
	rm -f *.idx *.ind *.ilg
	rm -f allanswers.tex allanswers.ans
	rm -rf _minted* _*.minted

distclean: clean
	rm -f $(PDF)
	rm -rf $(VENV)

FORCE:
$(PDF): $(MAIN) FORCE
	mkdir -p $(BUILD)/mermaid
	TEXINPUTS=".:$(BUILD):" latexmk -pdf -g -shell-escape -interaction=nonstopmode -outdir=$(BUILD) $(MAIN)
	cp $(BUILD)/$(PDF) $(PDF)