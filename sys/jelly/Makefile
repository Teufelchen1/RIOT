MODULE = jelly

SRC = jelly.c

ifneq (,$(filter saul_default,$(USEMODULE)))
  SRC += saul.c
endif
ifneq (,$(filter jelly_netif,$(USEMODULE)))
  SRC += gnrc_netif.c
endif

include $(RIOTBASE)/Makefile.base
