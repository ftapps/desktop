# SPDX-FileCopyrightText: 2026 Nextcloud GmbH and Nextcloud contributors
# SPDX-License-Identifier: GPL-2.0-or-later

add_library(nextcloudGuiSearch STATIC)

target_sources(nextcloudGuiSearch
  PRIVATE
    unifiedsearchresult.h
    unifiedsearchresult.cpp
    unifiedsearchresultslistmodel.h
    unifiedsearchresultslistmodel.cpp
)

add_subdirectory(qml)

target_link_libraries(nextcloudGuiSearch PRIVATE nextcloudCore)
