# Copyright (C) 2017 Jason Self <j@jxself.org>
# This program is free software: you can redistribute it and/or modify
# it under the terms of the GNU General Public License as published by
# the Free Software Foundation, either version 2 of the License, or
# (at your option) any later version.
#
# This program is distributed in the hope that it will be useful,
# but WITHOUT ANY WARRANTY; without even the implied warranty of
# MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
# GNU General Public License for more details.
#
# You should have received a copy of the GNU General Public License
# along with this program.  If not, see <http://www.gnu.org/licenses/>.
shell=/bin/sh
cc=cc
cflags=-Wall
prefix=/usr/local
exec_prefix=$(prefix)
bindir=$(exec_prefix)/bin
install_program=install

ihex2fw: ihex2fw.c
	$(cc) $(cflags) ihex2fw.c -o ihex2fw

clean:
	rm -f ihex2fw

install: ihex2fw
	$(install_program) -D ihex2fw $(DESTDIR)$(bindir)/ihex2fw