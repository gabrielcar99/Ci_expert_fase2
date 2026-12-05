# Makefile simples                                                              

# --- Variáveis de Configuração ---                                             
FILELIST = filelist.f

SIM_DIR = sim

LOG_VLOG  = $(SIM_DIR)/vlogan.log
LOG_COMP  = $(SIM_DIR)/comp.log
LOG_SIM   = $(SIM_DIR)/sim.log

# --- Alvos Principais ---                                                      

all: create_dir vlogan vcs simul verdi

# Cria pasta simulação                                                          
create_dir:
		mkdir -p $(SIM_DIR)

# 1. vlogan                                                                     
vlogan: create_dir
		vlogan -full64 -f $(FILELIST) -l $(LOG_VLOG)

# 2. Compilação e Elaboração                                                    
vcs: vlogan
		vcs -full64 -f $(FILELIST) -debug_access+all -kdb -l $(LOG_COMP) -o $(SIM_DIR)/simv -Mdir=$(SIM_DIR)/csrc
# 3. Simulação (Execução)                                                       
simul:
		cd $(SIM_DIR) && ./simv -l $(LOG_SIM)

# 4. Depuração Visual no Verdi                                                  
verdi:
		verdi -dbdir $(SIM_DIR)/simv.daidir -ssf $(SIM_DIR)/test.fsdb &

# Limpeza de arquivos temporários                                               
clean:
	rm -rf $(SIM_DIR)
	rm -rf verdiLog verdi_config_rc novas*
