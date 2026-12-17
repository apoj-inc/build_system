SHELL := /bin/bash
LAUNCH_PYTHON := $(shell ./build_system/utils/collect_lists.py)

TOPLEVEL ?= toplevel

BS_PATH := $(CURDIR)/build_system/vivado

CACHE_DIR ?= $(CURDIR)/.cache
LIST_DIR ?= $(CACHE_DIR)/lists
PROJECT_DIR ?= $(CACHE_DIR)/vivado/$(TOPLEVEL)
VARS_TCL ?= $(PROJECT_DIR)/vars.tcl

FILES_RTL_PATH ?= $(LIST_DIR)/files_rtl.lst
INCDIRS_PATH ?= $(LIST_DIR)/incdirs.lst

FILES_IP_PATH ?= $(LIST_DIR)/files_ip.lst

DEVICE ?= xc7k325tffg676-2L
DEVICE_NUMBER ?= 0

VERILOG_SOURCES := $(shell cat $(FILES_RTL_PATH) | tr '\n' ' ')
CONSTRAINTS_SOURCE ?= fpga/vivado/constraints/$(TOPLEVEL).xdc
ASSIGNMENTS_SOURCE ?= fpga/vivado/constraints/$(TOPLEVEL)_$(DEVICE).xdc
XCI_SOURCES := $(shell cat $(FILES_IP_PATH) | tr '\n' ' ')

compile: $(PROJECT_DIR)/$(TOPLEVEL).runs/impl_1/$(TOPLEVEL).bit

$(PROJECT_DIR)/$(TOPLEVEL).runs/impl_1/$(TOPLEVEL).bit: $(VERILOG_SOURCES) $(CONSTRAINTS_SOURCE) $(ASSIGNMENTS_SOURCE) $(XCI_SOURCES)
	mkdir -p $(PROJECT_DIR)
	cp $(BS_PATH)/setup_xpr.tcl $(PROJECT_DIR)/setup_xpr.tcl

	@echo set TOPLEVEL $(TOPLEVEL) > $(VARS_TCL)
	@echo set REPO_DIR $(CURDIR) >> $(VARS_TCL)
	@echo set FILES_RTL_PATH $(FILES_RTL_PATH) >> $(VARS_TCL)
	@echo set INCDIRS_PATH $(INCDIRS_PATH) >> $(VARS_TCL)
	@echo set CONSTRAINTS_SOURCE $(CONSTRAINTS_SOURCE) >> $(VARS_TCL)
	@echo set ASSIGNMENTS_SOURCE $(ASSIGNMENTS_SOURCE) >> $(VARS_TCL)
	@echo set FILES_IP_PATH $(FILES_IP_PATH) >> $(VARS_TCL)
	@echo set DEVICE $(DEVICE) >> $(VARS_TCL)

	@cd $(PROJECT_DIR);\
	vivado -mode tcl -source setup_xpr.tcl

program: $(PROJECT_DIR)/$(TOPLEVEL).runs/impl_1/$(TOPLEVEL).bit
	cp $(BS_PATH)/program_device.tcl $(PROJECT_DIR)/program_device.tcl

	echo set DEVICE_NUMBER $(DEVICE_NUMBER) >> $(VARS_TCL)

	@cd $(PROJECT_DIR);\
	vivado -mode tcl -source program_device.tcl

clean:
	rm -rf $(PROJECT_DIR)

clean_all:
	rm -rf $(CACHE_DIR)/vivado